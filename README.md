# Forgejo on Synology via Ansible

Idempotent Ansible role and playbook to deploy [Forgejo](https://forgejo.org/) on a Synology NAS with Container Manager (Docker Compose v2). Designed so the tracked tree can be published without your homelab identity or secrets.

## What it converges

- Install directories and `docker-compose.yml` under a configurable path (default `/volume1/docker/forgejo`)
- Forgejo container with SQLite, healthcheck, and host ports for HTTP + Git SSH
- Instance config via env (`DOMAIN`, `ROOT_URL`, `SSH_PORT`, `INSTALL_LOCK`, registration policy)
- Optional administrator user via `forgejo admin user create` (idempotent)

Dual `GITEA__*` / `FORGEJO__*` environment keys keep tag `10` and newer images aligned.

## Layout

```text
.
├── LICENSE
├── README.md
├── ansible.cfg
├── site.yml
├── tls.yml                       # controller-side issuance and DSM import
├── tasks/                        # TLS playbook tasks
├── inventory.ini.example
├── requirements.txt              # ansible-core
├── collections/requirements.yml  # community.docker
├── group_vars/all/
│   ├── vars.yml.example
│   └── vault.yml.example
└── roles/forgejo/
    ├── defaults/main.yml
    ├── meta/main.yml
    ├── tasks/{main,preflight,deploy,admin}.yml
    └── templates/docker-compose.yml.j2
```

Local files (gitignored after you copy the examples): `inventory.ini`, `group_vars/all/vars.yml`, `group_vars/all/vault.yml`.

## Prerequisites

**Controller**

```bash
uv python install 3.12
uv venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements.txt
ansible-galaxy collection install -r collections/requirements.yml
```

**Synology NAS**

- Container Manager installed and running
- SSH enabled for your deploy user
- Python 3.9+ from Package Center (Ansible target interpreter)
- SSH host key accepted once from the controller (`ssh user@nas`)

## Configure a private site

```bash
cp inventory.ini.example inventory.ini
cp group_vars/all/vars.yml.example group_vars/all/vars.yml
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
```

Edit `vars.yml`:

| Variable | Purpose |
|---|---|
| `ansible_host` / `ansible_user` | NAS connection |
| `ansible_python_interpreter` | Usually `/var/packages/Python3.9/target/usr/bin/python3` |
| `forgejo_domain` | Hostname used in clone URLs and `ROOT_URL` |
| `forgejo_web_port` / `forgejo_ssh_port` | Host publish ports (SSH often `2222` because DSM owns `22`) |
| `forgejo_ssh_listen_port` | In-container SSH listen port (default `2222`; must be `>1023` when `forgejo_user_uid` is non-root) |
| `forgejo_user_uid` / `forgejo_user_gid` | Data volume ownership (often `1026` / `100`) |
| `forgejo_admin_username` / `forgejo_admin_email` | Admin created when install lock is on |

Edit `vault.yml` and set `vault_forgejo_admin_password`. Encrypt if you want:

```bash
ansible-vault encrypt group_vars/all/vault.yml
```

Prefer leaving `vault.yml` untracked (default `.gitignore`). Only commit an encrypted vault if you also verify CI rejects plaintext (`$ANSIBLE_VAULT` header).

## Deploy

Become is required for Docker on stock DSM (`/var/run/docker.sock` is `root:root` `0660`). Scope sudo to the Docker CLI rather than `NOPASSWD: ALL`:

```text
your_ssh_user ALL=(ALL) NOPASSWD: /usr/local/bin/docker
```

```bash
# First deploy (vault + become prompts)
ansible-playbook site.yml --ask-vault-pass -K

# Dry run (safe on a blank NAS: skips template/compose until the install path exists)
ansible-playbook site.yml --check --diff --ask-vault-pass -K
```

If `vault.yml` is not encrypted, omit `--ask-vault-pass`.

## Verify

1. Open `http://<forgejo_domain>:<forgejo_web_port>/` — with `forgejo_install_lock: true` the web installer is skipped.
2. Sign in with the admin created by the playbook.
3. Git SSH listen check:

```bash
ssh -p 2222 -o BatchMode=yes git@<forgejo_domain>
# Expect: Permission denied (publickey).
```

## HTTPS through Synology DSM

DSM can serve a dedicated Forgejo hostname on port 443 while Forgejo listens on port 3000. The Ansible controller issues a Let's Encrypt certificate with [lego and Cloudflare DNS-01](https://go-acme.github.io/lego/dns/cloudflare/). Client traffic goes directly to the NAS, and DNS validation works without public port forwarding.

### First-time setup

1. Choose a hostname such as `git.example.com` and point its LAN DNS record at the NAS. If the public zone is in Cloudflare, use a token scoped to DNS edit and zone read for that zone.
2. On the controller, install [lego v5.9.0 or a compatible v5 release](https://github.com/go-acme/lego/releases) and make it available on `PATH` or set `forgejo_tls_lego_bin` to its path. Set `forgejo_tls_domain` and `forgejo_tls_acme_email` in the private site variables, and put the token in `vault_forgejo_tls_cloudflare_token`. Run `ansible-playbook tls.yml --ask-vault-pass` to issue the certificate. To test DNS validation first, add `-e forgejo_tls_staging=true`. Staging and production certificates use separate state directories.
3. In **Control Panel → Login Portal → Advanced → Reverse Proxy**, add an HTTPS source with the chosen hostname on port 443 and an HTTP destination of `127.0.0.1:3000`. Preserve the original `Host` header and forward `X-Forwarded-Proto: https`. In **Control Panel → Security → Certificate**, import the production `.crt`, `.key`, and `.issuer.crt` as a separate certificate named `Forgejo HTTPS`. Assign it to the Forgejo reverse proxy under **Settings**. Keep the controller's ACME state directory private and persistent.
4. Set `forgejo_root_url: "https://{{ forgejo_tls_domain }}/"` in private site variables and [deploy Forgejo](#deploy). After verifying HTTPS, set `forgejo_web_bind_address: "127.0.0.1"` and deploy again to bind the backend to loopback. Docker Engine versions before 28 can still expose loopback-bound ports to peers on the same network segment. Leave `forgejo_domain` and `forgejo_ssh_port` at their existing values to keep the advertised SSH clone URLs. [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

Run `ansible-playbook tls.yml --tags verify --ask-vault-pass` to check the HTTPS health endpoint, certificate trust and expiry. Test browser login and a Git fetch over HTTPS and SSH before relying on the new endpoint.

### Certificate renewal

Run `ansible-playbook tls.yml --ask-vault-pass` to issue or renew on the controller. You can replace the named certificate manually in DSM using the files reported by the playbook, or opt into the Ansible import after verifying DSM access.

For Ansible import, put the DSM administrator credentials in `vault_forgejo_tls_dsm_username` and `vault_forgejo_tls_dsm_password`. If DSM requires an authenticator code, provide a current code through the controller environment variable `FORGEJO_TLS_DSM_OTP` just before running the import. Set `forgejo_tls_dsm_url` to a trusted HTTPS management URL or forward DSM's loopback API over SSH. Keep the following tunnel open in a separate terminal when using the example URL `http://127.0.0.1:15000`.

```sh
ssh -NT -o ExitOnForwardFailure=yes -L 127.0.0.1:15000:127.0.0.1:5000 <user>@<nas>
```

Then run `ansible-playbook tls.yml --tags deploy --ask-vault-pass`. This replaces the existing non-default certificate with the configured description and checks the leaf fingerprint and HTTPS health after import. A retry skips the upload if DSM already serves the expected leaf. Run issuance ahead of the import if you need a fresh authenticator code. For an explicitly scheduled workflow with an appropriate DSM authentication method, `--tags issue,deploy` performs both steps.

Watch the served certificate from a machine that can resolve the LAN name. The verify tag fails if the chain or hostname is untrusted, health is degraded, or fewer than 21 days remain. If a replacement fails, check the proxy's certificate assignment in DSM. To roll back the HTTPS cutover, restore the previous `forgejo_root_url` and web bind address before redeploying.

## Idempotency and upgrades

- Re-run with unchanged config should report no meaningful drift (`pull: missing`, `recreate: auto`, admin create treats “already exists” as ok).
- First-run `--check` prints that directories would be created and skips compose until the path exists on a real run. After the path exists, `--check` exercises Docker in check mode.

### Release monitoring with Renovate

[Renovate](https://github.com/apps/renovate) watches the official Forgejo container registry for stable `major.minor.patch` tags and opens PRs updating the role default and example variables together. Put [the Renovate configuration](.github/renovate.json) on the default branch and select this repository when authorizing the GitHub app. Dependabot continues to track GitHub Actions and Python dependencies.

Review the update PR and schedule the NAS upgrade separately. The live Compose file and the private `group_vars/all/vars.yml` change during the maintenance window.

### Upgrade runbook

#### Prepare

1. Check the [Forgejo releases](https://forgejo.org/releases/) and choose an exact version. Read the [upgrade guide](https://forgejo.org/docs/latest/admin/upgrade/) and the breaking changes for each major version you are crossing. Review any affected mirrors, Actions workflows, webhooks, or authentication settings.
2. Check the current health and version. Run `git ls-remote <ssh-clone-url> HEAD` against a representative repository and save the result for comparison. Allow time for an offline backup and possible rollback.
3. On the NAS, use the deployed path and container name. Pull the target image while Forgejo is online. Keep the running image available for rollback.

```sh
cd /volume1/docker/forgejo || exit 1
project_dir=$PWD
container=forgejo
target_version='<target-version>'
target_image="codeberg.org/forgejo/forgejo:$target_version"
nas_docker() { sudo /usr/local/bin/docker "$@"; }

previous_image=$(nas_docker inspect --format '{{.Config.Image}}' "$container")
previous_image_id=$(nas_docker inspect --format '{{.Image}}' "$container")
printf 'Running image %s (%s)\n' "$previous_image" "$previous_image_id"
nas_docker exec "$container" forgejo --version
nas_docker pull "$target_image"
```

#### Back up and rehearse

Flush the queues and stop Forgejo so the database, repositories, and configuration are captured together. Run the archive commands as shown to preserve file ownership and include protected files such as the SSH host keys.

```sh
backup=$(mktemp -d "$project_dir/.backup.XXXXXX")
printf 'Rollback backup directory %s\n' "$backup"
printf '%s\n' "$previous_image_id" > "$backup/previous-image-id"
nas_docker exec -u git "$container" forgejo manager flush-queues --timeout 90s &&
  nas_docker stop --time 45 "$container" &&
  test "$(nas_docker inspect --format '{{.State.ExitCode}}' "$container")" = 0 &&
  nas_docker run --rm --network none --entrypoint /bin/sh \
    --mount "type=bind,src=$project_dir,dst=/source,readonly" \
    --mount "type=bind,src=$backup,dst=/backup" \
    "$previous_image_id" -ec '
      umask 077
      tar -C /source -czf /backup/forgejo.tar.gz data docker-compose.yml
      chown "$1:$2" /backup/forgejo.tar.gz
    ' sh "$(id -u)" "$(id -g)" &&
  (cd "$backup" && sha256sum forgejo.tar.gz > forgejo.tar.gz.sha256 &&
    sha256sum -c forgejo.tar.gz.sha256 &&
    tar -tzf forgejo.tar.gz > archive-files.txt)
```

Check the archive listing for `docker-compose.yml`, the SQLite database, the repositories, and the SSH keys. If the backup step fails, restart the previous container with `nas_docker start "$container"` before rescheduling the cutover.

For a major upgrade, restart the live container after the first backup. Rehearse on an extracted copy using the same Forgejo settings and UID/GID. The rehearsal container has no published ports or network access.

```sh
rehearsal="forgejo-rehearsal-${backup##*.}"
nas_docker start "$container"
mkdir "$backup/rehearsal"
nas_docker run --rm --network none --entrypoint /bin/sh \
  --mount "type=bind,src=$backup,dst=/backup" \
  "$previous_image_id" -ec 'tar -xzpf /backup/forgejo.tar.gz -C /backup/rehearsal data'
nas_docker inspect --format '{{range .Config.Env}}{{println .}}{{end}}' "$container" |
  awk '/^(USER_UID|USER_GID|GITEA__[^=]*|FORGEJO__[^=]*)=/' > "$backup/rehearsal.env"
nas_docker run -d --name "$rehearsal" --network none \
  --env-file "$backup/rehearsal.env" \
  --mount "type=bind,src=$backup/rehearsal/data,dst=/data" "$target_image"
```

Check startup logs and run `nas_docker exec "$rehearsal" wget -qO- http://127.0.0.1:3000/api/healthz`. Compare SQLite integrity and record counts before and after the migration, then stop and remove the rehearsal container. Repeat the backup during the live cutover to capture changes made since the rehearsal.

#### Deploy and verify

Leave Forgejo stopped after the final verified backup. Set `forgejo_version` to the target in your private `group_vars/all/vars.yml` and run the [deployment playbook](#deploy). For a direct NAS deployment, edit the `image:` line in the existing `docker-compose.yml`, run `nas_docker compose config --images` to confirm the target, and run `nas_docker compose up -d --wait --wait-timeout 120 --pull never` from the project directory. Keep the private Ansible version pin in sync.

Confirm the version at `/api/forgejo/v1/version` and check `/api/healthz`. Run `nas_docker exec -u git "$container" forgejo doctor check --all --log-file /tmp/forgejo-doctor.log`. Sign in to the web UI, fetch the repository over SSH, and compare its HEAD to the recorded value. Test any affected integrations before closing the maintenance window.

#### Roll back

If the upgrade fails, set `backup` to the final pre-upgrade backup directory. Stop the upgraded container and keep its data for recovery. Restore the archive using the previous image so file ownership and permissions are preserved.

```sh
previous_image_id=$(cat "$backup/previous-image-id")
(cd "$backup" && sha256sum -c forgejo.tar.gz.sha256) &&
  test ! -e "$backup/data-after-upgrade" &&
  nas_docker compose stop --timeout 45 &&
  mv "$project_dir/data" "$backup/data-after-upgrade" &&
  nas_docker run --rm --network none --entrypoint /bin/sh \
    --mount "type=bind,src=$project_dir,dst=/project" \
    --mount "type=bind,src=$backup,dst=/backup,readonly" \
    "$previous_image_id" -ec 'tar -xzpf /backup/forgejo.tar.gz -C /project'
```

Confirm the restored Compose image tag resolves to the recorded pre-upgrade image ID before running `nas_docker compose up -d --wait --wait-timeout 120 --pull never`. Restore the previous private Ansible pin, then recheck health, version, and Git access.

## Synology notes

1. **Python:** DSM system Python is often 3.8; set `ansible_python_interpreter` to Package Center Python 3.9+.
2. **Docker socket:** use `become` (and preferably a scoped sudoers rule for `/usr/local/bin/docker`).
3. **Timezone:** DSM has `/etc/localtime` but not `/etc/timezone` — only mount localtime.
4. **Data dir:** the role creates `{{ forgejo_install_path }}/data` before Compose starts.

## Reset a broken first install

If you previously used the web installer and need a clean SQLite DB:

```bash
ssh <ansible_user>@<ansible_host>
sudo rm -rf /volume1/docker/forgejo/data/*
sudo /usr/local/bin/docker restart forgejo
```

Then re-run the playbook so install lock and admin creation apply again.
