# Forgejo TLS on Synology DSM

DSM serves the Forgejo website over HTTPS on port 443 and proxies requests to Forgejo on `127.0.0.1:3000`. The Ansible controller issues the certificate and can upload renewals. Git over SSH continues to use the NAS hostname and its configured SSH port.

The examples use `git.example.com` for Forgejo HTTPS, `nas.example.com` for NAS management and Git SSH, and `192.168.1.10` for the NAS LAN address. Substitute your site values.

## How Let's Encrypt works here

The controller runs lego, an ACME client. For each DNS-01 validation, lego uses the Cloudflare API to publish a temporary TXT record under `_acme-challenge.git.example.com`. Let's Encrypt reads that public TXT record to confirm control of the hostname, then signs a certificate for it. Forgejo's web server can stay on the LAN without public port forwarding. The separate DNS-only A record tells clients where to reach the NAS. [Let's Encrypt DNS-01](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)

The controller stores the ACME account state, the site certificate, the issuer chain, and the private key. DSM serves the certificate and chain and uses the private key to complete HTTPS connections. Renewal issues a new certificate on the controller. DSM starts serving it after you replace the certificate assigned to the proxy. Use the served certificate's expiry date to track when renewal is needed. [Let's Encrypt certificate lifetimes](https://letsencrypt.org/docs/cert-lifetimes/)

## First-time setup

### 1. Prepare the controller

Confirm that Forgejo is already running on the NAS and that `http://127.0.0.1:3000/api/healthz` reports `"status": "pass"` from a NAS shell. If your site uses a different `forgejo_web_port`, use that port for the DSM proxy destination.

Install [lego v5.9.0 or a compatible v5 release](https://github.com/go-acme/lego/releases) on the controller and make it available on `PATH`. If it is installed elsewhere, set `forgejo_tls_lego_bin` to the executable's path. Add the hostname and ACME contact email to your private `group_vars/all/vars.yml`.

```yaml
forgejo_tls_domain: git.example.com
forgejo_tls_acme_email: admin@example.com
```

In Cloudflare, create an API token with `Zone:DNS:Edit` and `Zone:Zone:Read` for the zone that contains the hostname, or reuse a token with that scope from your password manager. Store it as `vault_forgejo_tls_cloudflare_token` in your encrypted `group_vars/all/vault.yml`. Use `uv run --locked ansible-vault edit group_vars/all/vault.yml` to update the local vault. [lego Cloudflare configuration](https://go-acme.github.io/lego/dns/cloudflare/)

### 2. Issue the certificate

For a first test of the Cloudflare token and DNS validation, use Let's Encrypt staging. Its certificates are for testing and belong in the separate `letsencrypt-staging` state directory. Use the production files for DSM. [Let's Encrypt staging environment](https://letsencrypt.org/docs/staging-environment/)

```sh
# Optional DNS-01 test
uv run --locked ansible-playbook tls.yml --tags issue --ask-vault-pass -e forgejo_tls_staging=true

# Production certificate
uv run --locked ansible-playbook tls.yml --tags issue --ask-vault-pass
```

The playbook prints the output directory. With default settings, production files are under `~/.local/share/forgejo-lego/letsencrypt/certificates/`. Keep the state directory private and include it in your controller backups. It contains the ACME account key and the Forgejo TLS private key.

```sh
forgejo_host=git.example.com
nas_ip=192.168.1.10
cert="$HOME/.local/share/forgejo-lego/letsencrypt/certificates/$forgejo_host"

openssl verify -verify_hostname "$forgejo_host" -untrusted "$cert.issuer.crt" "$cert.crt"
openssl x509 -in "$cert.crt" -noout -issuer -dates -ext subjectAltName
```

### 3. Create the DSM reverse proxy rule

In DSM, open **Control Panel → Login Portal → Advanced → Reverse Proxy → Create**. Enter the following settings and save the rule. Leave HSTS off during setup so you can roll back to HTTP if needed. [DSM reverse proxy settings](https://kb.synology.com/en-me/DSM/help/DSM/AdminCenter/system_login_portal_advanced)

| DSM field | Value |
|---|---|
| Reverse Proxy Name | `Forgejo` |
| Source protocol | HTTPS |
| Source hostname | `git.example.com` |
| Source port | `443` |
| Destination protocol | HTTP |
| Destination hostname | `127.0.0.1` |
| Destination port | `3000`, or your `forgejo_web_port` |

The backend should receive the original `Host` header and `X-Forwarded-Proto: https` so Forgejo can build links and handle HTTPS requests correctly. [Forgejo reverse proxy guide](https://forgejo.org/docs/v17.0/admin/setup/reverse-proxy/)

### 4. Import and assign the production certificate

1. Open **Control Panel → Security → Certificate → Add → Add a new certificate → Import certificate**.
2. Enter the description `Forgejo HTTPS` and leave **Set as default** unchecked.
3. Select the files from the controller's production certificate directory using the mapping below.
4. Open **Certificate → Settings**. In the service list, select `Forgejo HTTPS` for the Forgejo reverse proxy entry and save. If the entry is missing, confirm that the proxy rule was saved first. [DSM certificate import and assignment](https://kb.synology.com/en-us/DSM/help/DSM/AdminCenter/connection_certificate)

| DSM field | File for `git.example.com` |
|---|---|
| Private key | `git.example.com.key` |
| Certificate | `git.example.com.crt` |
| Intermediate certificate | `git.example.com.issuer.crt` |

### 5. Test the proxy, publish DNS, and cut over

From a LAN client, send an HTTPS request directly to the NAS while keeping the Forgejo hostname for certificate validation. Expect the health endpoint to return `"status": "pass"` and the login page to return HTTP 200.

```sh
curl -fsS --resolve "$forgejo_host:443:$nas_ip" "https://$forgejo_host/api/healthz"
curl -fsS --resolve "$forgejo_host:443:$nas_ip" -o /dev/null -w '%{http_code}\n' \
  "https://$forgejo_host/user/login"
```

In **Cloudflare → DNS → Records**, add an **A** record named `git` in the `example.com` zone and point it to the NAS LAN address. Set **Proxy status** to **DNS only**. For a name such as `git.home.example.com` in the same zone, use `git.home` as the record name. If your LAN has split DNS, publish the A record in the resolver your clients use instead. [Cloudflare DNS record management](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/)

```sh
dig +noall +answer +authority "$forgejo_host" A
curl -fsS "https://$forgejo_host/api/healthz"
```

If public DNS shows the new record and the LAN still shows no answer, the LAN resolver may have cached a negative response. The SOA line in the `dig` output can show its remaining TTL. Wait until normal LAN lookups return the NAS address before switching Forgejo's canonical URL.

Set `forgejo_root_url: "https://{{ forgejo_tls_domain }}/"` in the private site variables and [deploy Forgejo](README.md#deploy). Keep the existing `forgejo_domain` and `forgejo_ssh_port` for SSH clone URLs. For a direct Compose deployment, save a copy of the current Compose file, update both `GITEA__server__ROOT_URL` and `FORGEJO__server__ROOT_URL`, and run `docker compose config -q` followed by `docker compose up -d --wait --wait-timeout 120 --pull never` from the project directory. Keep the private Ansible value in sync.

After redeployment, check the site using normal DNS. Sign in over HTTPS and fetch a repository over HTTPS and its existing Git SSH URL.

```sh
uv run --locked ansible-playbook tls.yml --tags verify --ask-vault-pass
curl -fsS "https://$forgejo_host/api/forgejo/v1/version"
git ls-remote "https://$forgejo_host/OWNER/REPO.git" HEAD
git ls-remote "ssh://git@nas.example.com:2222/OWNER/REPO.git" HEAD
```

If you want to bind Forgejo's HTTP backend to loopback, set `forgejo_web_bind_address: "127.0.0.1"` and deploy again after verifying the proxy. Docker Engine versions before 28 can still expose loopback-bound ports to peers on the same network segment. [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

## Renew and verify

`tls.yml` is run on demand. Run the verification check regularly or configure an external monitor for the served HTTPS certificate. The `verify` tag checks the certificate chain, hostname, and Forgejo health, and fails when fewer than 21 days remain.

```sh
uv run --locked ansible-playbook tls.yml --tags verify --ask-vault-pass
uv run --locked ansible-playbook tls.yml --tags issue --ask-vault-pass
```

The `issue` tag runs lego v5's `run` command with the existing ACME state. It renews when due. Check the dates or SHA-256 fingerprint on the controller and compare them with what DSM serves. If the fingerprints already match, skip the import. [lego renewal behavior](https://go-acme.github.io/lego/references/ref-flags/#flags-related-to-certificate-renewal)

```sh
forgejo_host=git.example.com
cert="$HOME/.local/share/forgejo-lego/letsencrypt/certificates/$forgejo_host"
openssl x509 -in "$cert.crt" -noout -enddate -fingerprint -sha256
openssl s_client -connect "$forgejo_host:443" -servername "$forgejo_host" \
  -verify_hostname "$forgejo_host" -verify_return_error </dev/null |
  openssl x509 -noout -enddate -fingerprint -sha256
```

### Replace the certificate in DSM

1. Open **Control Panel → Security → Certificate → Add → Replace an existing certificate** and select `Forgejo HTTPS`.
2. Choose **Import certificate** and select the renewed production key, certificate, and intermediate files using the same mapping as for the first import.
3. Open **Certificate → Settings** and confirm that the Forgejo proxy is still assigned to `Forgejo HTTPS`. Run the verification check and confirm the served fingerprint matches the renewed file. [DSM certificate replacement](https://kb.synology.com/en-us/DSM/help/DSM/AdminCenter/connection_certificate)

### Opt-in Ansible import

The `deploy` tag replaces the existing named, non-default DSM certificate. Use the DSM import wizard for the initial certificate and assignment. Before relying on unattended renewals, test a replacement on your DSM version and confirm the assignment and endpoint survive it.

1. Put the DSM administrator credentials in `vault_forgejo_tls_dsm_username` and `vault_forgejo_tls_dsm_password`. Set `forgejo_tls_dsm_certificate_name` if the certificate description differs from `Forgejo HTTPS`.
2. Set `forgejo_tls_dsm_url` to a trusted HTTPS management URL. If DSM's management certificate doesn't validate for your hostname, SSH-forward the DSM loopback API instead. Set the URL to `http://127.0.0.1:15000` and keep this tunnel open in a separate terminal.
3. If DSM requires an authenticator code, issue or renew first so DNS validation finishes before you obtain the code. Provide a fresh code in the controller's `FORGEJO_TLS_DSM_OTP` environment variable immediately before import and unset it afterward.
4. Run the import from the controller. It skips the upload when DSM already serves the issued fingerprint and verifies the live endpoint after replacement. You can run both operations together with `--tags issue,deploy` when DSM authentication does not require a short-lived code.

```sh
# Terminal 1, when using an SSH tunnel
ssh -NT -o ExitOnForwardFailure=yes -L 127.0.0.1:15000:127.0.0.1:5000 your_ssh_user@nas.example.com

# Terminal 2, on the controller
uv run --locked ansible-playbook tls.yml --tags deploy --ask-vault-pass
uv run --locked ansible-playbook tls.yml --tags verify --ask-vault-pass
```

## Troubleshooting and rollback

| Symptom | Check |
|---|---|
| ACME DNS validation fails | Check that the Cloudflare token can edit the correct public zone and that its authoritative nameservers serve the challenge. Use staging while debugging. |
| HTTPS shows the Synology certificate or DSM landing page | Check the exact source hostname on the reverse proxy rule and the certificate selected for that entry under **Certificate → Settings**. Test with `curl --resolve` before changing DNS. |
| The proxy returns 502 | Check Forgejo health from the NAS at `http://127.0.0.1:3000/api/healthz` and confirm the proxy destination port. |
| The certificate file is fresh and clients still see the old expiry | Compare the served fingerprint to the local production certificate and replace or reassign the named DSM entry. |
| Forgejo sends links to the HTTP URL | Check `forgejo_root_url`, both Compose `ROOT_URL` environment entries, and the proxy's forwarded protocol header. |

For a failed certificate replacement, restore the previous valid certificate in DSM if you have its files, then check the proxy assignment and served fingerprint. For a failed first HTTPS cutover, restore the previous `forgejo_root_url` and web bind address in the private Ansible variables, redeploy Forgejo, and verify the old HTTP and SSH endpoints. Remove the new DNS record and DSM proxy rule if you abandon the HTTPS hostname.
