purple can retrieve SSH passwords automatically when you connect. Configure a password source per host and purple takes care of the rest. No manual password entry, no plaintext passwords in your config.

## How it works

When you connect to a host that has a password source configured, purple sets itself as the SSH_ASKPASS program (a mechanism in OpenSSH that allows an external program to provide passwords non-interactively) by passing three environment variables to the SSH process:

- `SSH_ASKPASS` points to the purple binary itself
- `SSH_ASKPASS_REQUIRE=force` tells SSH to always invoke the askpass program, unconditionally. OpenSSH's alternative `prefer` mode only enables askpass when `DISPLAY` or `WAYLAND_DISPLAY` is set in the environment, so inside a headless ssh session on Linux (where both are empty) `prefer` would fall back to the TTY prompt and purple's password handoff would break. `force` bypasses that gate
- `PURPLE_HOST_ALIAS` and `PURPLE_CONFIG_PATH` tell the askpass subprocess which host to look up

When SSH needs a password, it invokes the purple binary as a subprocess. Purple parses the SSH config, finds the `# purple:askpass` comment for that host, retrieves the password from the configured source and prints it to stdout. SSH reads it and authenticates.

## When a host has no password source

Key pushes, remote directory listings, file transfers, container commands and tunnel starts run in the background while the TUI keeps drawing. Those runs have no terminal to prompt on, so purple never lets `ssh` try: it passes `-o BatchMode=yes` when the host has no password source and no password you typed earlier this session. The run then ends at once with `Permission denied` instead of waiting on a prompt you cannot see.

A host that may load a PIV token or smart card runs without `BatchMode`. See [PKCS#11 tokens](#pkcs11-tokens-piv-and-smart-cards).

These options reach the `ssh` purple starts. OpenSSH runs a second `ssh` of its own for a `ProxyJump` hop and builds that command from `-l`, `-p`, `-J`, `-F` and `-v` alone, so none of the options above travel with it and a jump host keeps whatever its own `Host` block says.

The hop does inherit the environment. Every background run therefore sets `SSH_ASKPASS` to purple and `SSH_ASKPASS_REQUIRE=force`, even with nothing to answer with, which keeps a bastion's password prompt off the terminal. With nothing to give, purple exits and the hop reports `Permission denied`.

For a key push or a remote listing purple asks you instead. A prompt opens in the TUI naming the host, with a toggle that decides where the password goes:

- **remember in keychain** stores it in the OS keychain and writes `# purple:askpass keychain` on the host, so every later connection finds it by itself.
- **this session only** keeps it in memory until you quit purple. Nothing reaches disk. Every later background operation on that host reuses it, so a file explorer session asks once rather than once per directory.

`Enter` submits, `Tab` moves to the toggle, `Space` flips it and `Esc` skips the host. Selecting several hosts in the push picker gives you one prompt per host that needs one, in picker order.

A host whose source is 1Password, Bitwarden, Proton Pass, pass, the Vault KV secrets engine or a custom command gets no prompt. That source answered and the server still refused, so the source is what needs attention: an unlocked vault, a corrected item or a renamed field. The message names the source.

A refusal that came from a jump host gets no prompt either. `ssh` names the hop that refused. A password typed for the target would never reach that hop, so purple names it and leaves it to you. Give that jump host its own password source and try again. A host reaching its bastion through `ProxyCommand` is read the same way as one using `ProxyJump`.

## Security keys (FIDO2)

A host that signs in with a FIDO2 security key may want the key's PIN. A YubiKey holding an `ed25519-sk` or `ecdsa-sk` key is the common case. A terminal connect asks for the PIN on the terminal. When that host also has a password source, the PIN prompt reaches purple instead of `ssh`. purple then asks for the PIN on the terminal itself.

A tunnel start, a file explorer listing and a key push run in the background. When one of them needs a PIN, purple opens a **Security Key** prompt in the TUI that names the host and the key file. `Enter` submits, `Esc` cancels. Touch the key when it blinks: every new `ssh` connection needs a touch on a key that requires user presence, which is the default for `-sk` keys.

purple keeps the PIN in memory per key file until you quit. It never writes the PIN to disk or to the keychain. Like a typed password, it travels in the environment of each `ssh` run, never in its arguments.

A wrong PIN costs one attempt on the key. A YubiKey locks after three wrong PINs in a row until you replug it and blocks FIDO2 after eight, so purple never tries a PIN on its own:

- A PIN you type goes out once, with the operation that asked for it. Other runs only reuse it after that run proved it right.
- When the key refuses, purple drops the PIN, reopens the prompt and says why. No later run hands that PIN out again.
- One `ssh` gets the PIN at most once, even when it offers the key twice (the key plus its certificate).
- Runs on several hosts that share a key get its PIN at least two seconds apart. A wrong PIN fails before the key asks for a touch, so when one host finds the PIN wrong, the others hold it back.

Container commands and snippets reuse a PIN you already entered through a tunnel, a listing or a key push. They cannot ask for one themselves, so a container listing says the host needs a PIN.

purple never answers a PIN prompt with a password. Handing out a PIN needs OpenSSH 8.5 or newer: from that release on, a server cannot send a prompt that reads like a PIN prompt.

## PKCS#11 tokens (PIV and smart cards)

A host can sign in with a key on a PIV token or smart card. A YubiKey in PIV mode is a common example. purple treats a host as one that may load a token when a `Host`, pattern or `Match` block for it sets `PKCS11Provider` or `SmartcardDevice`. An `IdentityFile pkcs11:` line counts too.

Some OpenSSH builds load the token inside `ssh` itself. Fedora and RHEL ship such a build. Under `BatchMode=yes` it skips the token. With `IdentitiesOnly yes` no key is then left to offer. purple therefore leaves `BatchMode` out for these hosts. Every prompt still goes to purple and never to the terminal, so a background run cannot hang. This needs OpenSSH 8.4 or newer, the first release that honors `SSH_ASKPASS_REQUIRE`. On an older `ssh` purple keeps `BatchMode`.

purple never answers a token PIN prompt (`Enter PIN for '...'`), from a password source or with a password you typed. A wrong PIN costs the token an attempt. A PIV token locks after three. Load the token into ssh-agent once instead:

```bash
ssh-add -s /usr/lib64/libykcs11.so.2
```

Background runs then use the key from the agent. On a terminal connect purple says the same when a token PIN prompt reaches it.

## Trusting a host on first contact

Background runs also pass `-o StrictHostKeyChecking=yes`, so a host that is not in `known_hosts` yet is refused rather than asked about on a terminal you cannot reach. purple opens a dialog naming the host and asks whether to trust it on this first contact. `y` records the key and continues, `n` skips the host.

The dialog shows no fingerprint. `ssh` prints none under strict checking. Fetching one would mean a second trip to the very host that is asking to be trusted. Compare the key out of band when the host matters.

A terminal connect to a host with a password source asks just like plain `ssh` does. purple shows the fingerprint question on the terminal. Type `yes` or paste the full fingerprint to trust the host. Anything else counts as no.

A host key that **changed** is a different matter and gets no trust dialog. That keeps the existing warning, because a changed key can mean the server was reinstalled or that someone is intercepting the connection.

## Bastion authentication

When you connect through a `ProxyJump` chain, ssh authenticates each hop in turn. Purple inspects the prompt argument SSH passes to askpass (`<user>@<host>'s password:`) to identify which hop is being authenticated, then looks up that host's own `# purple:askpass` source. Each hop can use a different credential source: keychain on the bastion, Vault KV on the target, or any combination.

Prompt-based resolution is restricted to the hosts in the connection's ProxyJump chain. A malicious server cannot send a crafted prompt that names an unrelated entry in your `~/.ssh/config` to coax purple into returning that entry's credential.

A prompt purple cannot place in that chain gets nothing. Neither does a prompt naming nobody while a bastion is in the path. This covers both the password you typed and a configured source, so the machine in front of your target never gets the credential meant for the target.

A bastion counts whether you write it as `ProxyJump` or as `ProxyCommand`. It counts just as much when it sits on a `Host *` or `Match` block the host inherits from. purple asks `ssh -G` for the answer, so it sees the same route ssh does. `ProxyCommand none` means direct, as long as it sits above the pattern it opts out of: ssh uses the first value it finds.

The case this rules out: a host behind a bastion whose server asks over keyboard-interactive without naming itself, such as a bare `Password:`. purple reports that instead of prompting, because an answer would be held back for the same reason. There is no config change that fixes this one: the prompt text is the server's. Reach the host without a bastion. A key works too.

A prompt that does name its host but resolves to nothing, such as a bastion written as `ProxyJump ops@jump.example.com` with no `Host` block of its own, is refused for the same reason and does have a fix: give that bastion a `Host` block, which puts it in the chain and lets it carry its own password source.

That limit comes from SSH, not from purple. ssh authenticates each hop in turn and the prompt does not always say which hop is asking, so any tool filling in a stored password hits the same wall. Answering anyway is what hands your target's password to the machine in front of it.

## Prompt filtering

Purple checks the prompt text (passed as the first argument by SSH) to avoid responding to the wrong prompts. A key passphrase prompt (when SSH asks for the password to decrypt a private key, which is different from a server password) gets no answer, so SSH moves on to the next key. A host key question never gets a password: purple asks it on the terminal, see [Trusting a host on first contact](#trusting-a-host-on-first-contact). Any other yes/no question gets no answer. Neither does a permission question such as `ControlMaster=ask` or `AddKeysToAgent=ask`, so it never waits on a terminal that a session is using.

A security key PIN prompt never gets a password; see [Security keys (FIDO2)](#security-keys-fido2). A PKCS#11 token PIN prompt gets no answer at all; see [PKCS#11 tokens](#pkcs11-tokens-piv-and-smart-cards). A notice asking you to touch a security key gets no answer and starts no password lookup.

## Retry detection

If the password is wrong, SSH calls ASKPASS again. Purple detects retries using a timestamp marker file at `~/.purple/.askpass_<alias>`. The marker is keyed on the resolved hop alias, so a wrong password on one ProxyJump hop does not block askpass on the next hop. If the marker was created within 60 seconds, purple knows the previous password was rejected. It removes the marker and exits with an error so SSH falls back to the normal interactive password prompt. This prevents infinite loops with wrong passwords. After a successful connection purple clears every `.askpass_*` marker it owns so rapid reconnects are not blocked by stale state.

A background run arms no marker at all. It passes `-o NumberOfPasswordPrompts=1`, so the `ssh` purple starts asks once and the loop the marker exists to break cannot form. Keeping it would instead refuse the second `ssh` of a two-step operation, such as the remote home lookup followed by its listing. A `ProxyJump` hop runs without that option, so it keeps ssh's own three attempts. The interactive path keeps those three attempts too, along with the marker.

A password you typed in the TUI travels in the environment of that one `ssh` run and never in its arguments.

## Global defaults

Purple checks for a password source in this order:

1. Per-host source from `# purple:askpass` in the SSH config
2. Global default from `~/.purple/preferences` (the `askpass=` setting)

Press `Ctrl+D` in the password source picker to set a global default.

## Setting a password source

### In the TUI

Open the host form (`e` to edit, `a` to add), navigate to the **Password Source** field and press `Space` to open the picker. Select a source and fill in the required details. The picker lists each source with its HashiCorp/vendor name so there is no ambiguity. For example, the Vault KV secrets engine appears as **HashiCorp Vault KV**, clearly distinct from the **Vault SSH role** field directly above it in the same form (which configures the Vault SSH secrets engine for certificate signing). Both fields are independent and can be set on the same host.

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

### Proton Pass

**Value:** `proton:Vault/Item/field`

Proton Pass is Proton's password manager. purple integrates with it via the official Proton Pass CLI (`pass-cli`).

Install:

```bash
curl -fsSL https://proton.me/download/pass-cli/install.sh | bash
```

Documentation: [https://protonpass.github.io/pass-cli/](https://protonpass.github.io/pass-cli/).

Authentication is a one-time `pass-cli login`, which by default opens a sign-in URL in your browser and polls until you complete it. For headless or scripted use, skip the browser and pass a Personal Access Token via the env var:

```bash
PROTON_PASS_PERSONAL_ACCESS_TOKEN=pst_xxx... pass-cli login
```

Configure the source per host via the **Password Source** picker (the form lists "Proton Pass" as an entry) or set it directly with `proton:Vault/Item/field`. To make Proton Pass the global default, press `Ctrl+D` in the password source picker (see [Global defaults](#global-defaults) above).

On every connect, purple translates `proton:Vault/Item/field` to `pass-cli item view --vault-name Vault --item-title Item --field field`. The pass-cli session persists on disk after login. If pre-flight detects that the user is not logged in (via `pass-cli test`), purple prompts for a PAT on stdin and runs `pass-cli login` before the connection proceeds.

Security: the PAT only travels through the `PROTON_PASS_PERSONAL_ACCESS_TOKEN` env var on the `pass-cli login` child process. It is never passed in argv and never propagated to SSH, snippet, tunnel, container or file-browser subprocesses.

### pass

**Value:** `pass:path/to/entry`

Runs `pass show path/to/entry` and returns the first line. Uses [pass](https://www.passwordstore.org/).

### Vault KV (HashiCorp Vault)

**Value:** `vault:secret/path#field`

Reads a static password from the **HashiCorp Vault KV v2 secrets engine** (the key-value secret store, version 2, which supports versioning). Runs `vault kv get -field=field secret/path`. Defaults to the `password` field if no `#field` is specified. Requires the `VAULT_ADDR` environment variable (the URL of your Vault server) to be set and an active Vault session (`vault login` or `VAULT_TOKEN`).

This is the **Vault KV** integration. It is distinct from **Vault SSH certificate signing**, which uses a different Vault secrets engine to mint short-lived SSH certificates instead of passwords. See [[Vault SSH Certificates]] for that feature. A host can use Vault KV for its password and Vault SSH for its certificate at the same time.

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
