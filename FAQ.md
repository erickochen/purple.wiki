### Does purple modify my existing SSH config?

Only when you add, edit, delete or sync. Auto-sync runs on startup for providers that have it enabled (toggle per provider, on by default except Proxmox and NetBox). All writes are atomic with automatic backups.

### How do I restore my SSH config after a bad edit?

purple keeps the last 5 backups next to your config as `~/.ssh/config.bak.<timestamp>`. Copy the latest one back over `~/.ssh/config`. Your config as it was before purple's very first launch is kept separately as `config.original` in the data directory and is never overwritten.

### Will purple break my comments or formatting?

No. purple preserves comments, indentation and unknown directives through every read-write cycle. Consecutive blank lines are collapsed to one.

### Does purple need a daemon or background process?

No. It's a single binary. Run it, use it, close it.

### How is the TUI organized?

Six top-level pages: Hosts, Tunnels, Containers, Snippets, Keys and AI. `Tab` and `Shift+Tab` cycle through them. Everything else (forms, pickers, the file explorer) opens as an overlay on top of the current page. Press `?` anywhere for the keybindings of the current page and `:` for Jump, the universal fuzzy search bar that finds any host, tunnel, container, snippet or action in one keystroke.

### Does purple send my SSH config anywhere?

No. Your config never leaves your machine. Provider sync calls cloud APIs to fetch server lists. The TUI checks GitHub for new releases on startup (cached for 1 hour). No config data is transmitted in either case.

### Can I use purple with Include files?

Yes. Hosts from Include files are displayed in the TUI but never modified. purple resolves Include directives recursively (up to depth 16) with tilde and glob expansion.

### How does password management work?

Configure a password source per host (Enter on the Password Source field in the host form) and purple retrieves the password automatically when you connect via the SSH_ASKPASS mechanism. See [[Password Management]] for details on each source.

### Can I manage Docker or Podman containers?

Yes. Press `Tab` from the Hosts page until you reach the dedicated Containers page. Every Docker and Podman container across every cached host appears in one list, grouped per host. Shell in with `Enter`, tail logs with `l`, restart with `K`, stop with `S`, run a one-off command with `e`, or cycle a whole compose stack with `Ctrl-K`. `R` refreshes every host in parallel. The per-host `C` overlay still works for a single-host modal. Auto-detects Docker or Podman. No agent, no web UI, no ports to open. See [[Container Management]].

### Does the container view require root?

No. The SSH user just needs permission to run Docker or Podman commands (e.g. membership in the `docker` group).

### Can I transfer files?

Yes. Press `F` on any host to open the remote file explorer. Local files on the left, remote on the right. See [[File Explorer]].

### How do I manage SSH tunnels?

Two ways. Press `Tab` from the Hosts page to reach the dedicated Tunnels page: every forward across all hosts in one sortable, searchable list, with live throughput, a per-client process roster and a channel swimlane for active tunnels. Or press `T` on a host for the per-host overlay. Add with `a`, edit with `e`, start or stop with `Enter`. LocalForward, RemoteForward and DynamicForward are all supported. See [[SSH Tunnels]].

### Can I run the same command on many hosts at once?

Yes. Save it as a snippet and run it from the Snippets page (`Tab` from the Hosts page) or with `r` on a host. Multi-select hosts with `Space` and run on all visible hosts with `R`. The CLI covers scripted runs: `purple snippet run NAME --tag prod --parallel`. Snippets support `{{param}}` placeholders with defaults; a form asks for the values at run time. See [[Command Snippets]].

### Can I push an SSH key to many hosts at once?

Yes. On the Keys page (`Tab` from the Hosts page) press `p` on a key, pick hosts with `Space` and confirm. purple appends the `.pub` to each host's authorized_keys idempotently and reports Appended, AlreadyPresent or Failed per host. Hosts that use Vault SSH certificates are skipped automatically. See [[Keys]].

### What cloud providers are supported?

AWS EC2, Azure, DigitalOcean, GCP (Compute Engine), Hetzner, i3D.net, Leaseweb, Linode (Akamai), NetBox, Oracle Cloud Infrastructure (OCI), OVHcloud, Proxmox VE, Scaleway, Tailscale, Teleport, TransIP, UpCloud and Vultr. See [[Cloud Providers]].

### How does provider sync handle name conflicts?

Synced hosts get an alias prefix (e.g. `do-web-1` for DigitalOcean). If a name collides with an existing host, purple appends a numeric suffix (`do-web-1-2`).

### What happens when a server is deleted from my cloud provider?

The next sync marks it stale instead of deleting it: the host dims and sorts to the bottom. It clears automatically when the server comes back. `X` in the provider list purges all stale hosts of a provider after a confirmation, while `purple sync --remove` deletes them straight away. Filter them with `tag=stale`.

### Can I add two accounts of the same provider?

Yes. Press `a` in the provider list to add a second config with a label (e.g. work and personal). Each labeled config syncs in its own lane. The CLI uses `provider:label` syntax: `purple provider add digitalocean --label work`, then `purple sync digitalocean:work`.

### Can I use purple on Windows?

Not natively. purple runs on macOS and Linux. On Windows, use WSL and install purple inside your WSL distribution with `curl -fsSL getpurple.sh | sh`. Windows Terminal renders the TUI correctly.

### Does purple work with ProxyJump bastion hosts?

Yes. purple uses the system ssh binary with your config, so ProxyJump chains work transparently. Connecting, file transfer, container management and snippets all work through ProxyJump. Each hop can have its own `# purple:askpass` source, so the bastion and the target can pull credentials from different keychains, password managers or Vault paths. See [[Password Management]] for the full mechanism.

### Why does ping show "proxied" for some hosts?

A host with a `ProxyCommand` (Teleport nodes, `ssh -W` helpers, cloudflared) is only reachable through that helper, so a direct TCP probe to its HostName says nothing. purple skips the probe and shows the host as proxied. ProxyJump hosts are different: they inherit the ping result of their bastion.

### How do I speed up the file explorer?

Add ControlMaster to your SSH config. See [[File Explorer]] for the recommended configuration.

### What is the difference between Vault KV and Vault SSH in purple?

Both use HashiCorp Vault but different secrets engines. **Vault KV** reads a static password from a KV v2 path and feeds it to SSH via askpass. Configured as a password source with `vault:secret/path#field`. **Vault SSH** signs your SSH public key on demand via the Vault SSH secrets engine. purple caches the resulting certificate at `~/.purple/certs/<alias>-cert.pub` and OpenSSH presents it alongside your key. A single host can use both at the same time. See [[Password Management]] and [[Vault SSH Certificates]].

### How do I set up Vault SSH certificate signing?

Enable the SSH secrets engine on your Vault server and configure a role (e.g. `ssh-client-signer/sign/engineer`). Run `vault login` so the `vault` CLI is authenticated. In purple, set `vault_role` on the cloud provider for fleet-wide inheritance, or set `vault_ssh` on an individual host as an override. You no longer need to export `VAULT_ADDR` in your shell: set `vault_addr=<URL>` on the provider for fleet-wide inheritance, add a `# purple:vault-addr <url>` comment on an individual host as an override, or pass `--vault-addr <URL>` on `purple vault sign`. Press `V` in the host list to bulk-sign, or just connect and purple signs on demand. See [[Vault SSH Certificates]] for the full walkthrough including policy snippets and troubleshooting.

### Why did my signed certificate expire mid-session?

Short answer: it did not affect your session. OpenSSH only reads the certificate at connect time, so an established session keeps running until you disconnect. purple renews certificates automatically when the remaining lifetime drops below 5 minutes (or half the total TTL for sub-5-minute roles) or on the next connect, whichever happens first. The TTL itself is set on the Vault role, not by purple.

### Does purple work with Vaultwarden?

Yes. Configure the Bitwarden CLI to point to your server with `bw config server https://your-vaultwarden-url`, then use `bw:item-name` as the password source. See [[Password Management]].

### How many hosts can purple handle?

purple is tested with configs containing 1000+ hosts. Search remains instant. The TUI renders smoothly at any size.

### Why is the crate called `purple-ssh`?

The name `purple` was taken on crates.io. The binary is still called `purple`.

### Does purple require an account or subscription?

No. No account, no signup, no telemetry. purple is a local binary. The only network request it makes on its own is a GitHub release check for updates (cached 1 hour).

### How do I troubleshoot connection problems?

Run with `--verbose` to enable debug logging, then `purple logs --tail` in another terminal. Logs are written to `~/.purple/purple.log` with fault domain prefixes: `[external]` for remote host or third-party tool errors, `[config]` for local configuration issues and `[purple]` for internal errors. Set `PURPLE_LOG=trace` for maximum detail. See [[Troubleshooting]] for the full guide.

### Can AI assistants use purple?

Yes. `purple mcp install` connects Claude Code, Codex CLI, VS Code, Claude Desktop or Cursor to purple's Model Context Protocol server. In the TUI, `c` on the AI tab does the same. The assistant can list hosts, inspect them, run commands and manage containers through your SSH config. purple asks you before a command changes a host. Claude Desktop users can install a one-click `.mcpb` bundle from the [GitHub releases page](https://github.com/erickochen/purple/releases/latest). See [[MCP Server]] for setup instructions.

### How do I keep the MCP server safe when an AI agent is driving it?

Set a limit per tag on the AI tab: Read only, Ask always or Never ask. Hosts without a limit get Ask always, so purple asks before every change. A host with several tags takes the strictest limit. Tag production as Read only and an agent can look but never change. `p` on the AI tab pauses every change at once. Every call is appended to `~/.purple/mcp-audit.log` as a JSON line and shows up in the activity feed on the AI tab. See [[MCP Server]] for the limits, the approval flow and the full audit log schema.

### Where do I answer when an AI agent wants to change a host?

A client that supports MCP elicitation, such as Claude Code, shows the question itself. For a client that cannot, such as Claude Desktop, purple shows a toast plus a count in the tab bar. Press `W` on any top page to see the command, the reason and the limit that decided. `y` runs it, `n` declines it. `purple mcp approve` does the same from a shell.

### Can I change the color theme?

Press `m` in the host list to open the theme picker with live preview. 11 built-in themes are included. You can also set the theme via CLI:

```bash
purple theme list
purple theme set "Dracula"
```

### Does purple follow the XDG Base Directory specification?

Yes, once you set the variables. With `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME` or `XDG_CACHE_HOME` set (or a `PURPLE_CONFIG_DIR`, `PURPLE_DATA_DIR`, `PURPLE_STATE_DIR` or `PURPLE_CACHE_DIR` override) purple keeps that category under `$XDG_..._HOME/purple`: preferences, snippets, providers and themes are config, certificates and the original SSH config backup are data, history, recents and logs are state, the container cache and version check are cache. Existing files are copied over on the first run and `~/.purple` is left untouched. Without those variables everything stays in `~/.purple`. See [[Getting Started#where-purple-keeps-its-files|Getting Started]] for the full table.

### Can I create custom themes?

Yes. Place TOML files in `~/.purple/themes/`. Only `name` is required. Missing color slots fall back to the default Purple theme. See [[Themes]] for the full guide with all configurable color slots, ANSI overrides and examples.

### How do I update purple?

Run `purple update`. It self-updates curl-installed binaries; when purple was installed via Homebrew or cargo it prints the right command instead (`brew upgrade erickochen/purple/purple` or `cargo install purple-ssh`). On a Nix install it points you to Nix. Upgrade your profile there. With a flake input or a channel, update that and rebuild. AUR users update through their package manager. Restart a connected AI client after the update, because it keeps the purple it started. When `purple update` installs the new version itself, it names the clients to restart. The TUI shows a badge when a new release is out, with the update step that fits your install.

### How do I see what changed in the latest release?

Press `n` inside purple to open the What's New overlay. After an upgrade a sticky toast reminds you. From the CLI, run `purple whats-new` for recent releases or `purple whats-new --since 2.40.0` to scope the range. See [[Whats New]].

### Which terminal emulators work?

Any terminal that supports ANSI escape codes. Developed and tested primarily on Ghostty. Also tested with iTerm2, Terminal.app, Alacritty, kitty, WezTerm, Warp and Windows Terminal (via WSL). Respects NO_COLOR and adapts to three color tiers: modifiers only, ANSI 16 and truecolor.

### Can purple use kitty's ssh kitten or another ssh wrapper?

Yes. Put `env PURPLE_SSH_COMMAND=kitten ssh` in `kitty.conf` (kitty only) or `ssh_command=kitten ssh` in `~/.purple/preferences` (everywhere). Any wrapper that takes ssh arguments works. Steps and details in [[Getting Started#using-a-different-ssh-command|Getting Started]].

### Can purple use its own SSH config file?

Yes. Put `ssh_config=~/.ssh/purple_config` in `~/.purple/preferences` or set `PURPLE_SSH_CONFIG`. Add `Include ~/.ssh/purple_config` at the top of `~/.ssh/config` so plain `ssh` still sees those hosts. ssh reads only that file for connections purple starts, so settings those connections need go in a `Host *` block at the end of the purple file, below at least one host. Steps and details in [[Getting Started#using-an-alternate-config|Getting Started]].

### Does purple work with Teleport?

Yes, as a provider. Log in with `tsh login`, add Teleport in the provider list (`S`) or with `purple provider add teleport --user root` and sync. Every node from `tsh ls` shows up as a host that connects through the Teleport proxy. Steps in [[Cloud Providers#teleport|Cloud Providers]].
