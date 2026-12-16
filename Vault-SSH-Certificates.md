purple integrates with the [HashiCorp Vault SSH secrets engine](https://developer.hashicorp.com/vault/docs/secrets/ssh/signed-ssh-certificates) in signed-certificates mode. Vault signs your SSH public key on demand and returns a short-lived certificate that OpenSSH presents alongside your private key. No shared passwords, no long-lived credentials on servers, revocation by expiry.

This is distinct from the **Vault KV** password source documented in [[Password Management]]. Both features use the same HashiCorp Vault product but different secrets engines:

- **Vault KV** reads a static password from a KV v2 path and feeds it to SSH via askpass
- **Vault SSH** signs your SSH public key so the server accepts a certificate instead of a password or key

A single host can use either, both or neither.

## How signed SSH certificates work

A quick mental model before you touch any config. There are five pieces:

1. **A Vault SSH CA**. A signing keypair that lives inside Vault's SSH secrets engine. You generate it once with `vault write ssh-client-signer/config/ca generate_signing_key=true`. Vault keeps the private half. You distribute the public half to every SSH server.
2. **A role**. A named template (`ssh-client-signer/sign/engineer`) on the Vault side that constrains what kind of cert clients can request. The role controls TTL, allowed users, allowed extensions and so on.
3. **Server-side trust**. Each SSH server is told to trust the Vault SSH CA via `TrustedUserCAKeys` in `/etc/ssh/sshd_config`. Without this step the server has no idea what the certificate means and rejects it.
4. **A client keypair**. Your normal `~/.ssh/id_ed25519`. Vault never sees the private half. You hand it the public half (`id_ed25519.pub`) for signing.
5. **A signed certificate**. The output of a sign request. A short-lived file (`id_ed25519-cert.pub`) that OpenSSH automatically presents alongside the private key when it sees a matching `CertificateFile` directive in the SSH config.

purple automates the signing (item 5 above, plus the SSH config wiring) for every host with a configured role. Items 1, 2, 3 and 4 are one-time HashiCorp infrastructure work. The setup walkthrough below covers them end to end.

## First-time setup

If you already have a working Vault SSH CA, trusted on your servers, skip ahead to [Configuration](#configuration). Otherwise run through these steps once.

### 1. Enable the SSH secrets engine

```bash
vault secrets enable -path=ssh-client-signer ssh
```

The `-path=` flag controls the mount. Pick anything you like. The rest of the wiki uses `ssh-client-signer/` to match HashiCorp's own examples.

### 2. Generate the signing CA

```bash
vault write ssh-client-signer/config/ca generate_signing_key=true
```

Vault generates an internal keypair and stores the private half. Read the public half back so you can distribute it:

```bash
vault read -field=public_key ssh-client-signer/config/ca
```

Save the output to a file you can copy to your servers in step 4:

```bash
vault read -field=public_key ssh-client-signer/config/ca > /tmp/vault-ssh-ca.pub
```

### 3. Create a role

```bash
vault write ssh-client-signer/roles/engineer \
    key_type=ca \
    allow_user_certificates=true \
    allowed_users="*" \
    default_user="ubuntu" \
    default_extensions='{"permit-pty":""}' \
    ttl="60m" \
    max_ttl="60m"
```

A few things to note:

- `key_type=ca` and `allow_user_certificates=true` are mandatory for client cert signing
- `allowed_users="*"` lets the cert log in as any Unix user. Tighten this if you have a fixed user
- `default_user` is the principal embedded in the cert when the client does not request one. Without a principal, OpenSSH refuses the cert. purple does not pass a principal at sign time, so `default_user` MUST be set on the role
- `default_extensions` controls what the cert can do. `permit-pty` is the bare minimum for an interactive shell. Add `permit-port-forwarding`, `permit-agent-forwarding` etc. as needed
- `ttl` is the lifetime each signed cert gets. 60 minutes is a sensible starting point. purple renews automatically before expiry

### 4. Trust the CA on every SSH server

On every server you want to log into with a signed certificate:

```bash
# Copy the public key from step 2 onto the server
sudo install -m 644 /tmp/vault-ssh-ca.pub /etc/ssh/vault-ssh-ca.pub

# Tell sshd to trust it
echo 'TrustedUserCAKeys /etc/ssh/vault-ssh-ca.pub' | sudo tee -a /etc/ssh/sshd_config
sudo systemctl reload sshd
```

This is the most common reason a "perfectly signed" cert fails: the server has not been told who signed it. If you skip this step every signed cert will be ignored and SSH will fall back to password or key auth.

### 5. Authenticate the vault CLI on your laptop

purple shells out to the `vault` CLI under your own identity. The CLI needs:

- A Vault server address. purple resolves this from four sources in order of precedence (highest wins): (1) the CLI flag `purple vault sign --vault-addr <URL>`, (2) a per-host `# purple:vault-addr <url>` comment in `~/.ssh/config`, (3) a per-provider `vault_addr=<URL>` line in `~/.purple/providers`, (4) the inherited shell `VAULT_ADDR` env var (the vault CLI's own default, used only as a fallback). For the HashiCorp Vault SSH secrets engine this means you no longer need to export `VAULT_ADDR` in your shell. Configure it once in the TUI host or provider form and every signing path picks it up. URLs with an explicit `http://` or `https://` scheme are forwarded to the vault CLI as you typed them, so an entry like `https://vault.corp.example.com` reaches the server on its standard HTTPS port and clears strict `Host`-header ACLs on HAProxy, nginx or other HTTP/1.1 proxies sitting in front of Vault. Bare hostnames (no scheme) are prepended with `https://` and fall back to Vault's default `:8200` port, matching the local dev pattern where `vault.local` points at a stock Vault server
- A valid token. Either run `vault login` (interactive, writes `~/.vault-token`) or export `VAULT_TOKEN` directly
- For Vault Enterprise namespaces: export `VAULT_NAMESPACE`. purple inherits the env so this just works
- A Vault policy granting `update` (which covers `sign`) on the role path:

  ```hcl
  path "ssh-client-signer/sign/engineer" {
    capabilities = ["update"]
  }
  ```

Verify with a manual sign before letting purple do it:

```bash
vault write -field=signed_key ssh-client-signer/sign/engineer \
    public_key=@$HOME/.ssh/id_ed25519.pub
```

If this returns a cert blob you are done with the prerequisites. purple uses the same vault CLI invocation under the hood.

### 6. Make sure you have an SSH keypair

purple reads the public key from `<IdentityFile>.pub` and falls back to `~/.ssh/id_ed25519.pub`. Generate one if you do not have one yet:

```bash
ssh-keygen -t ed25519 -C "$USER@$(hostname)"
```

ed25519 is the recommended type. RSA and ECDSA also work as long as the matching `.pub` sibling exists. purple does not generate keys for you.

## Configuration

### In the TUI

The host form and the provider form both expose Vault SSH as a dedicated field, completely separate from the Password Source field used by the Vault KV integration. A single host can configure both without any overlap.

**Host form** (`a` to add, `e` to edit a host):

1. Press `↓` to expand optional fields if not already expanded
2. Scroll to the **Vault SSH Role** field
3. Press `Space` to pick from roles already configured on other hosts or providers. You can also type a role path manually, e.g. `ssh-client-signer/sign/engineer`. The picker only appears when at least one role exists elsewhere in your config
4. Leave empty to inherit from the provider (when the host belongs to one)
5. After entering a role, a new **Vault SSH Address** field appears right below. Leave it empty to inherit from the provider default or the shell `VAULT_ADDR` env var. Fill it in with e.g. `http://127.0.0.1:8200` to write a `# purple:vault-addr <url>` comment on the host block. The field is progressively disclosed: it only renders and is tab-navigable while a role is set. Clearing the role hides the field but keeps the address in form state so it reappears if you re-enter a role
6. Save with `Enter`. purple writes `# purple:vault-ssh <role>` into the SSH config block and adds a `CertificateFile` directive on the next successful sign

The host form also has a separate **Password Source** field. Press `Space` on it to open the picker and select `HashiCorp Vault KV` (or any other source) if you want the host to use a static password from Vault KV in addition to, or instead of, certificate signing. The two fields never share state.

**Provider form** (`S` to open providers, `a`/`e` on a provider, expand with `↓`):

1. Scroll to the **Vault SSH Role** field
2. Type a role path that every host synced from this provider should inherit
3. A **Vault SSH Address** field appears right below the role field once the role is set. Fill it in to write `vault_addr=<URL>` into the provider section of `~/.purple/providers`. Every host synced from this provider inherits the address unless it sets its own `# purple:vault-addr` comment
4. Save. Individual hosts can still override the inherited role and address via the host form

**Detail panel**: when a host has a resolved Vault SSH role, the detail panel shows a dedicated `VAULT SSH` section with the role name (last path segment) and source (host override or `(from <provider>)` when inherited) and the remaining certificate lifetime. The full role path and address are visible in the edit form (`e`). This is distinct from the `Password` line in the connection section, which reflects the Vault KV (or other) askpass source. A host with both a Vault SSH role and a `vault:` password source will see both rendered independently.

### Provider level vs. host level

Two configuration scopes and two inheritable fields:

- **Provider config** (`~/.purple/providers`) accepts `vault_role` and `vault_addr` fields per provider section. Every host synced from that provider inherits both. Easiest way to enroll a whole fleet
- **Host block** (`~/.ssh/config`) accepts `# purple:vault-ssh <role>` and `# purple:vault-addr <url>` comments on a single host. Each overrides the matching provider default independently. Use for one-offs or when a host needs a different signing role or a different Vault server than its siblings

Host-level always wins over provider-level for both fields. Clearing a host field falls back to inheritance. `vault_addr` and `vault_role` are resolved independently, so a host can override just the role while still inheriting the address, or vice versa.

```
[aws]
token = ...
vault_role = ssh-client-signer/sign/engineer
vault_addr = https://vault.example.com:8200
```

```
Host prod-db-1
    HostName 10.0.3.14
    User deploy
    IdentityFile ~/.ssh/id_ed25519
    CertificateFile ~/.purple/certs/prod-db-1-cert.pub
    # purple:vault-ssh ssh-client-signer/sign/dba
    # purple:vault-addr https://vault.example.com:8200
```

## Certificate cache

Signed certificates are written atomically to the data directory, `~/.purple` unless you use XDG paths (see [[Getting Started#where-purple-keeps-its-files|Getting Started]]):

```
~/.purple/certs/<alias>-cert.pub
```

One file per host alias. Files are created with `0600` permissions via the same atomic-write pattern used everywhere else in purple.

The cache path is wired into your SSH config via a `CertificateFile` directive on the matching host block. purple writes the directive when the host has none yet. It also repoints a directive that names a missing or expired `<alias>-cert.pub` of another host in the certs folder, as an older rename can leave behind. A `CertificateFile` that points anywhere else is never overwritten. When such an old line sits in a block purple cannot edit, like an `Include` file, purple shows a warning with the cert path to set by hand.

Rename a host in the form or through a provider sync and its cert file and `CertificateFile` line move to the new alias. On a host with a Vault SSH role, purple owns the `*-cert.pub` files in its certs folder: once a cert you signed by hand there expires, purple signs a new one and points the host at it. Keep hand-signed certs outside that folder to manage them yourself.

To inspect a cached certificate:

```bash
ssh-keygen -L -f ~/.purple/certs/prod-db-1-cert.pub
```

This is also what purple runs under the hood to compute the renewal countdown.

## Signing certificates

### On every SSH action

purple signs the certificate automatically whenever it opens an SSH connection to a host that has a Vault SSH role configured and the cached certificate is missing, expired or within the renewal threshold. This covers connecting (TUI Enter and `purple <alias>` from the CLI), opening the file browser, transferring files and every container action (the per-host container view and the Containers tab: listing, logs, inspect, start, stop, restart and exec). No flag required. The TUI detail panel reflects external `purple vault sign` actions (from another shell, or another purple instance) within one render frame via mtime-based cache invalidation. No 5-minute TTL wait.

If the host you are connecting to sits behind a `ProxyJump` bastion, purple resolves the entire jump chain via `ssh -G` and signs every hop that has a Vault SSH role configured before the target. This works for both per-host `ProxyJump` directives and the more common pattern of inheriting `ProxyJump` from a wildcard or `Match` block in the SSH config. Wildcard inheritance is invisible when reading the host's own block, but `ssh -G` reflects the real resolved value, so a target that gets its bastion from `Host *prod*` is handled the same as one with an explicit directive. Multi-hop chains (target → mid → bastion) are walked end to end and signed in dependency order, deepest hop first.

### Bulk signing from the TUI

Press `V` in the host list to sign certificates for every signable host in one pass. Useful after `vault login` at the start of the day to pre-warm the cache.

- The confirm dialog shows only the hosts that actually need signing. Hosts with a still-valid cached certificate are skipped automatically and the dialog mentions this
- Progress is shown in the status bar as `Signing N/M: <alias> (V to cancel)`
- Press `V` a second time during a run to cancel. The currently in-flight host finishes; the rest is skipped
- If three consecutive signatures fail the bulk run is aborted with the underlying error message. Fix the issue (re-run `vault login`, fix the role path, etc.) and press `V` again to start fresh

### Bulk signing from the CLI

```bash
purple vault sign my-host                                         # sign a single host
purple vault sign --all                                           # sign every host with a Vault SSH role configured
purple vault sign --all --vault-addr https://vault.example.com:8200  # override the Vault server address for this run
```

`--all` skips hosts that have no role configured and skips hosts whose cached certificate is still valid.

The `--vault-addr <URL>` flag is available on both the single-host and `--all` forms. It sits at the top of the precedence order: flag > per-host `# purple:vault-addr` comment > per-provider `vault_addr=` > inherited shell `VAULT_ADDR` env var. Useful when testing a staging Vault server, or when your shell has no `VAULT_ADDR` exported and you have not stored one in config yet. Invalid values (empty, whitespace, control chars, >512 bytes) are rejected before any signing happens.

### Force re-sign

There is no explicit force flag. To force a fresh signature, delete the cached cert and either reconnect or press `V`:

```bash
rm ~/.purple/certs/prod-db-1-cert.pub
purple vault sign prod-db-1
```

### Renewal threshold

Certificates are renewed automatically when their remaining lifetime drops below 5 minutes. For sub-5-minute roles purple falls back to a proportional threshold (half the total TTL) so a freshly signed cert is not re-signed immediately. The underlying TTL is set on the Vault role. Short TTLs are fine. purple handles renewal transparently.

## Detail panel status

The detail panel shows certificate status for the selected host under the `VAULT SSH` heading:

- **Green** when a valid certificate exists (shows remaining lifetime)
- **Red** when the certificate is expired or invalid
- **Muted** when no certificate has been signed yet

## Virtual tags

Two virtual tags let you filter hosts by their Vault integration:

- `tag:vault-ssh` matches every host using the Vault SSH secrets engine (inherited or host-level)
- `tag:vault-kv` matches every host using the Vault KV secrets engine as a password source

These tags are derived at runtime and appear in the tag picker alongside provider names and `stale`. They never overlap: a host with only a `vault:` askpass source gets `vault-kv` and not `vault-ssh`, and vice versa. A host with both gets both.

## CLI equivalent

purple invokes the `vault` CLI internally. The equivalent manual command is:

```bash
vault write -field=signed_key ssh-client-signer/sign/engineer \
    public_key=@$HOME/.ssh/id_ed25519.pub
```

## Troubleshooting

**`Vault permission denied for role '<role>'`.** Your token lacks `update` capability on the role path. Check your Vault policy and re-run `vault login`.

**`Vault token missing or expired`.** Run `vault login` or export `VAULT_TOKEN`. Also verify the Vault server address points at the right server. For Vault Enterprise namespaces export `VAULT_NAMESPACE`.

**`vault` CLI fails with connection refused or wrong scheme.** You no longer need to export `VAULT_ADDR` in your shell. Set it in the host form **Vault SSH Address** field, in the provider form, or pass `--vault-addr <URL>` on the CLI. purple resolves the address in the order flag > per-host `# purple:vault-addr` > per-provider `vault_addr=` > shell `VAULT_ADDR`.

**`Public key not found: <path>`.** purple resolves the public key from `<IdentityFile>.pub` and falls back to `~/.ssh/id_ed25519.pub`. Either add an IdentityFile directive pointing at a key whose `.pub` sibling exists or generate the key pair with `ssh-keygen -t ed25519`.

**Cert is signed but the server still asks for a password.** The server has not been told to trust the Vault SSH CA. Re-do step 4 of the setup walkthrough (`TrustedUserCAKeys` + `systemctl reload sshd`). To verify, run `ssh -v <alias>` and check the debug output for `Server accepts key: ... CA ...`.

**`no valid principals`.** OpenSSH refuses a cert that has no principals. Set `default_user` on the Vault role or pass `valid_principals` at sign time. purple does not pass principals so the role default must be configured.

**`role not found`.** The role path is wrong or the SSH secrets engine is mounted at a different path. Confirm with `vault list ssh-client-signer/roles`.

**Certificate expired mid-session.** OpenSSH only reads the certificate at connect time. An expired certificate does not affect an established session. The next connect, file transfer or container action triggers automatic renewal.

**Cached cert is stuck on a stale value.** Delete the file under `~/.purple/certs/` and reconnect or press `V` to re-sign.

**Vault CLI binary not on PATH.** purple runs `vault` from your `PATH`. Install the [Vault CLI](https://developer.hashicorp.com/vault/install) and verify with `which vault`.

## Related

- [[Password Management]] for the Vault KV password source
- [[Cloud Providers]] for the provider-level `vault_role` field
- [[Keybindings]] for the `V` bulk-sign key
