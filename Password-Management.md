# Password Management

purple can retrieve SSH passwords automatically when you connect. Configure a password source per host and purple takes care of the rest. No manual password entry, no plaintext passwords in your config.

## How it works

When you connect to a host that has a password source configured, purple sets itself as the SSH_ASKPASS program (a mechanism in OpenSSH that allows an external program to provide passwords non-interactively) by passing three environment variables to the SSH process:

- `SSH_ASKPASS` points to the purple binary itself
- `SSH_ASKPASS_REQUIRE=prefer` tells SSH to use askpass even when a TTY (terminal) is available
- `PURPLE_HOST_ALIAS` and `PURPLE_CONFIG_PATH` tell the askpass subprocess which host to look up

When SSH needs a password, it invokes the purple binary as a subprocess. Purple parses the SSH config, finds the `# purple:askpass` comment for that host, retrieves the password from the configured source and prints it to stdout. SSH reads it and authenticates.

## Prompt filtering

Purple checks the prompt text (passed as the first argument by SSH) to avoid responding to the wrong prompts. It skips key passphrase prompts (when SSH asks for the password to decrypt a private key, which is different from a server password) and host key verification prompts ("yes/no", when connecting to a server for the first time) by exiting with an error, which makes SSH fall back to interactive input.

## Retry detection

If the password is wrong, SSH calls ASKPASS again. Purple detects retries using a timestamp marker file in `~/.purple/askpass_markers/`. If the marker was created within 60 seconds, purple knows the previous password was rejected. It removes the marker and exits with an error so SSH falls back to the normal interactive password prompt. This prevents infinite loops with wrong passwords.

## Global defaults

Purple checks for a password source in this order:

1. Per-host source from `# purple:askpass` in the SSH config
2. Global default from `~/.purple/preferences` (the `askpass=` setting)

Press `Ctrl+D` in the password source picker to set a global default.

## Setting a password source

### In the TUI

Open the host form (`e` to edit, `a` to add), navigate to the Password Source field and press `Enter` to open the picker. Select a source and fill in the required details.

### From the CLI

```bash
purple password set myserver        # prompts for password, stores in OS keychain
purple password remove myserver     # removes from keychain
```

## Supported sources

### OS Keychain

**Value:** `keychain`

Uses the macOS Keychain (the built-in credential store on macOS) via the `security` command or Linux Secret Service (the equivalent on Linux, accessed through GNOME Keyring or KDE Wallet) via `secret-tool`. Service name: `purple-ssh`. Account name: the host alias.

This is the only source that stores the actual password. Auto-prompts on first connect if no password is stored. Auto-removes the keychain entry when the source changes away from keychain.

### 1Password

**Value:** `op://Vault/Item/field`

Runs `op read op://Vault/Item/field` to retrieve the password. Requires the `op` CLI installed and authenticated.

### Bitwarden

**Value:** `bw:item-name`

Runs `bw get password item-name` to retrieve the password. Requires the `bw` CLI. Auto-prompts for master password when the vault is locked (purple detects the locked state and runs `bw unlock` to get a session token). Works with Vaultwarden. The Bitwarden session token is cached for the duration of the purple session.

### pass

**Value:** `pass:path/to/entry`

Runs `pass show path/to/entry` and returns the first line. Uses [pass](https://www.passwordstore.org/).

### HashiCorp Vault

**Value:** `vault:secret/path#field`

Runs `vault kv get -field=field secret/path`. KV v2 secrets (HashiCorp Vault's key-value secret store, version 2, which supports versioning). Defaults to `password` field if no `#field` is specified. Requires the `VAULT_ADDR` environment variable (the URL of your Vault server) to be set.

### Custom command

**Value:** `my-script %a %h`

Any command that prints the password to stdout. Purple substitutes `%a` with the host alias and `%h` with the hostname before executing. Optional `cmd:` prefix (so `cmd:my-script %a` and `my-script %a` are equivalent).

## Password sources in your config

Password sources are stored as SSH config comments:

```
Host myserver
    HostName 10.0.1.5
    User deploy
    # purple:askpass keychain
```

This means they survive manual config edits, are visible to anyone reading the config file and are preserved through purple's round-trip parsing.
