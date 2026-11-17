The primary interface is the TUI. The CLI subcommands below are alternatives for scripting and automation.

## General

```bash
purple                              # launch the TUI
purple myserver                     # connect if exact match, otherwise open TUI with search
purple -c myserver                  # direct connect (skip the TUI)
purple --config ~/other/ssh_config  # use alternate config file
purple tunnel list --config ~/x     # --config also works after a subcommand
purple --list                       # list all configured hosts
purple update                       # self-update to latest version
purple whats-new                    # print release notes since your last-seen version
purple whats-new --since 2.40.0     # only entries newer than 2.40.0
purple --verbose                    # enable debug-level logging
purple --completions zsh            # generate shell completions (bash, zsh, fish)
purple --demo                       # launch with built-in demo data
purple --theme "Catppuccin Mocha"   # launch with a specific theme (session only)
```

Without `--config`, purple reads the file named by `PURPLE_SSH_CONFIG`, then `ssh_config` in the preferences file, then `~/.ssh/config`. See [[Getting Started#using-an-alternate-config|Getting Started]].

## Host management

```bash
purple add deploy@10.0.1.5:22          # quick-add (user@host:port)
purple add user@host --alias name       # quick-add with custom alias
purple add user@host --key ~/.ssh/id_ed25519  # quick-add with key
purple import hosts.txt                 # bulk import from file
purple import --known-hosts             # import from ~/.ssh/known_hosts
```

## Provider management

```bash
purple provider add digitalocean --token YOUR_TOKEN
purple provider add aws --profile default --regions us-east-1,eu-west-1
purple provider add aws --token AKID:SECRET --regions us-east-1,eu-west-1
purple provider add aws --token AKID:SECRET:SESSION_TOKEN --regions us-east-1   # STS session credentials
purple provider add aws --regions us-east-1                 # credentials from the AWS_* environment variables
purple provider add aws --profile org-prod --regions eu-west-1 --ssm auto       # route through Session Manager
purple provider add proxmox --url https://pve:8006 --token user@pam!token=secret
purple provider add gcp --token /path/to/sa-key.json --project my-project --regions us-central1-a
purple provider add azure --token /path/to/sp.json --regions SUBSCRIPTION_ID
purple provider add tailscale                               # local CLI, no token
purple provider add tailscale --token tskey-api-YOUR_KEY    # API
purple provider add oracle --token ~/.oci/config --compartment OCID --regions eu-amsterdam-1
purple provider add oracle --token ~/.oci/config --profile ADMIN_USER --compartment OCID   # a profile other than DEFAULT
purple provider add ovh --token APP_KEY:APP_SECRET:CONSUMER_KEY --project PROJECT_ID
purple provider add leaseweb --token YOUR_API_KEY
purple provider add i3d --token YOUR_API_KEY
purple provider add transip --token /path/to/private-key.pem
purple provider add transip --token BEARER_TOKEN
purple provider add teleport --user root                    # local tsh CLI, tsh login first
purple provider add netbox --url https://netbox.example.com --token nbt_YOUR_TOKEN
purple provider add netbox --url https://netbox.example.com --token-stdin --filter "status=active&tag=ssh"
purple provider add netbox --url https://netbox.example.com --token-stdin --interface mgmt0 --ssh-port 2222
purple provider add digitalocean --token TOKEN --no-auto-sync
purple provider list
purple provider remove digitalocean
```

### Multiple accounts per provider

Add a second account of the same provider (e.g. work AWS + personal AWS) by giving each config a label. The TUI add-flow (press `a` in the provider list) walks you through the labeling. From the CLI:

```bash
purple provider add digitalocean --label work --token dop_v1_xxx
purple provider add digitalocean --label personal --token dop_v1_yyy

purple provider remove digitalocean:work       # remove just the work config
purple provider remove digitalocean            # remove ALL DigitalOcean configs
```

Labels: lowercase letters, digits and dashes only. Max 32 chars. No leading or trailing dash.

A labeled config gets `<short label>-<label>` as its alias prefix unless you pass `--prefix`, so two accounts never collide on the same host names. The short label is the prefix that provider already uses, which is not always its name: `--label work` on DigitalOcean gives `do-work`, on Proxmox VE `pve-work` and on AWS `aws-work`.

For AWS accounts under an Organization, point each label at a profile that assumes that account's role. See [Cloud Providers](Cloud-Providers#aws-ec2) for the `~/.aws/config` side:

```bash
purple provider add aws --label prod --profile org-prod --regions eu-west-1
purple provider add aws --label dev --profile org-dev --regions eu-west-1
```

Adding a provider that already has a config updates that config in place and keeps the values you leave out. purple says so when it happens. A bare config and a labeled one cannot live side by side, so `--label` is refused while a bare config exists. To end up with two, add the second one from the TUI with `a` in the provider list: it names the existing config first, then opens the form for the new one.

## Syncing

```bash
purple sync                     # sync all configured providers
purple sync digitalocean        # sync ALL configs of one provider
purple sync digitalocean:work   # sync one labeled config
purple sync --dry-run           # preview changes
purple sync --remove            # remove hosts deleted from provider
```

## Tunnels

```bash
purple tunnel list                              # list all tunnels
purple tunnel list myserver                     # list tunnels for a host
purple tunnel add myserver L:8080:localhost:80  # add forward
purple tunnel remove myserver L:8080:localhost:80
purple tunnel start myserver                    # start tunnel (Ctrl+C to stop)
```

## Snippets

```bash
purple snippet list                                # list all snippets
purple snippet add NAME "COMMAND"                  # add a snippet
purple snippet add NAME "COMMAND" --description "desc"
purple snippet add check-path "df -h {{path:/tmp}}"  # parameterized
purple snippet remove NAME
purple snippet run NAME myserver                   # run on single host
purple snippet run NAME --tag prod                 # run on hosts with tag
purple snippet run NAME --all                      # run on all hosts
purple snippet run NAME --all --parallel           # run concurrently
```

## Themes

```bash
purple theme list                  # list available themes (built-in + custom)
purple theme set <name>            # set the active theme
```

The `--theme` flag overrides the theme for a single session without saving:

```bash
purple --theme "Catppuccin Mocha"  # session-only override
```

11 built-in themes are included. Custom themes can be added as TOML files in `~/.purple/themes/`.

## Password management

```bash
purple password set myserver        # store password in OS keychain
purple password remove myserver     # remove from keychain
```

## Vault SSH

```bash
purple vault sign my-host                                         # sign a single host via the HashiCorp Vault SSH secrets engine
purple vault sign --all                                           # sign every host with a Vault SSH role configured
purple vault sign my-host --vault-addr https://vault.example.com  # override the Vault server address for this run
purple vault sign --all --vault-addr http://127.0.0.1:8200        # same flag works with --all
```

Flags:

- `--vault-addr <URL>`: override the Vault server address for this signing run. Precedence: flag > per-host `# purple:vault-addr` comment > per-provider `vault_addr=` in `~/.purple/providers` > inherited shell `VAULT_ADDR` env var. Lets you sign without exporting `VAULT_ADDR` in your shell

See [[Vault SSH Certificates]] for setup and policy.

## MCP server

```bash
purple mcp                                       # start MCP server for AI agents (stdio JSON-RPC)
purple mcp --read-only                           # make every host Read only for this server
purple mcp --approval-wait 120                   # seconds a call waits for your yes or no (default 45)
purple mcp --no-audit                            # disable the audit log
purple mcp --audit-log /path/to/audit.log        # custom audit log path
purple --config ~/other/ssh_config mcp           # with custom SSH config
```

Connect AI clients and answer their questions:

```bash
purple mcp install                               # list the AI clients purple found
purple mcp install claude cursor                 # connect clients by name
purple mcp install --all                         # connect every client found
purple mcp status                                # found and connected state per client
purple mcp uninstall cursor                      # remove purple from a client
purple mcp uninstall --all                       # remove it from every client it connected
purple mcp approve                               # answer the calls that wait for your yes or no
```

The client names are `claude`, `codex`, `vscode`, `claude-desktop` and `cursor`. `install` and `uninstall` exit with code 1 when a client failed. The server flags cannot be combined with a subcommand.

Every tool call is appended to `~/.purple/mcp-audit.log` as JSON Lines. Commands are logged with known secret shapes masked. `log_commands = false` in `mcp-policy.toml` writes `<redacted>` instead.

See [[MCP Server]] for limits, approval, the `.mcpb` Claude Desktop bundle and available tools.

## Logging

```bash
purple logs                         # print log file path (~/.purple/purple.log)
purple logs --tail                  # follow log output in real time
purple logs --clear                 # delete the log file
```

Pass `--verbose` to any command to enable debug-level logging. Or set `PURPLE_LOG` (trace, debug, info, warn, error, off) for finer control. See [[Troubleshooting]] for details on log format and fault domains.

## Environment variables

| Variable | Effect |
|----------|--------|
| `PURPLE_LOG` | Log level: trace, debug, info, warn, error or off. Wins over `--verbose` |
| `PURPLE_SSH_COMMAND` | Program that runs interactive logins instead of `ssh`, e.g. `kitten ssh`. Wins over the `ssh_command` preference |
| `PURPLE_SSH_CONFIG` | SSH config file purple reads and writes. Wins over the `ssh_config` preference, `--config` wins over it |
| `PURPLE_NO_UPDATE_CHECK` | Set it to any value to turn off the version check on TUI startup. Same effect as `update_check=false` in `~/.purple/preferences`. `purple update` keeps working |
| `PURPLE_TOKEN` | Provider API token for `purple provider add` when you do not want it on the command line |
| `PURPLE_CONFIG_DIR`, `PURPLE_DATA_DIR`, `PURPLE_STATE_DIR`, `PURPLE_CACHE_DIR` | Directory for that category of purple files, used as given (a leading `~/` expands to your home). Wins over the XDG variables |
| `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME` | Base directory for that category; purple uses the `purple` subdirectory. Must be absolute. Unset means `~/.purple` |
| `VAULT_ADDR` | Fallback Vault SSH address when no `--vault-addr`, host or provider address is set |
| `NO_COLOR` | Disable color output |

See [[Getting Started#where-purple-keeps-its-files|Getting Started]] for the file categories.
