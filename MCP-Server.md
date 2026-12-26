purple ships a built-in MCP server for SSH: AI agents can list your SSH hosts, inspect them, run commands and manage containers through typed tools. You decide how far they go. A limit per tag says when purple asks you first, the AI tab shows every call and nothing changes a host that you set to Read only. No API keys needed.

## What is MCP?

MCP (Model Context Protocol) is a standard for connecting AI coding assistants to external tools. purple implements an MCP server so AI agents like Claude Code, Codex CLI, VS Code, Claude Desktop and Cursor can query your SSH hosts, run commands and manage containers programmatically.

## Connect a client

One command connects a client:

```bash
purple mcp install claude
```

| Name | Client | How purple connects it |
|------|--------|------------------------|
| `claude` | Claude Code | runs `claude mcp add` in the user scope |
| `codex` | Codex CLI | runs `codex mcp add` |
| `vscode` | VS Code | runs `code --add-mcp` |
| `claude-desktop` | Claude Desktop | macOS: opens a bundle, you choose Install. Linux: writes `claude_desktop_config.json` |
| `cursor` | Cursor | writes `~/.cursor/mcp.json` |

```bash
purple mcp install claude cursor   # several at once
purple mcp install --all           # every client found on this machine
purple mcp install                 # list what purple found
purple mcp status                  # found and connected state per client
purple mcp uninstall cursor        # remove purple from a client
purple mcp uninstall --all         # remove it from every client it connected
```

In the TUI, press `c` on the AI tab. `Space` checks a client, `Enter` connects the checked ones and `y` copies the fragment for any other client.

Good to know:

- purple touches a client only when you ask for it.
- For Cursor purple writes the config file. It keeps every other key in place and saves `<file>.purple-backup` before the first change. A config file that does not parse is left alone. Restart Cursor after connecting.
- VS Code has no command to remove a server. `purple mcp uninstall vscode` prints the steps: MCP: List Servers, select purple, Uninstall.
- The client starts `purple mcp` by itself as a child process. You never start the server by hand.

### Claude Desktop

```bash
purple mcp install claude-desktop
```

On macOS this opens a small bundle in Claude Desktop. Choose Install there. purple waits up to 90 seconds for that and then says whether it is connected. The bundle adds the icon, the description and the links to the page of purple in Claude Desktop. It starts the `purple` you already have, so `purple update` keeps it current. Restart Claude Desktop after an update to start the new version. The version, icon and description on its page stay those of the bundle: run the command above again to refresh them. An entry purple wrote to `claude_desktop_config.json` before is taken out once the bundle is in.

- Did you choose Install after the wait? Run the command once more, so purple takes the old entry out. `purple mcp status` says `connected twice` until then.
- purple writes `claude_desktop_config.json` instead on Linux, in a script without a terminal, when the bundle does not open and when your entry there has keys of its own, such as `env`. Restart Claude Desktop after that.
- A bundle from a GitHub release that is turned on stays as it is. Uninstall it first to switch.
- Claude Desktop shows `Unknown developer` for a bundle that is not in its own directory. That is expected.
- To remove purple, open Settings, Plugins, purple in Claude Desktop and choose Uninstall. `purple mcp uninstall claude-desktop` prints these steps while the bundle is there.

Each [GitHub release](https://github.com/erickochen/purple/releases/latest) also has a `.mcpb` (MCP Bundle) that carries its own `purple` binary. Download it and double-click to install. It stays at its version until you install a newer one.

Claude Desktop cannot show the approval question. You answer it in purple: press `W` in the TUI or run `purple mcp approve` in a shell. See [Approval](#approval).

### Other MCP clients

Any MCP client that supports stdio transport can use purple. Point it to the `purple mcp` command:

```json
{
  "mcpServers": {
    "purple": {
      "command": "purple",
      "args": ["mcp"]
    }
  }
}
```

### Custom SSH config path

Set `ssh_config=~/other/ssh_config` in the preferences file once and every client reads that file. A client config can also pass `--config`:

```json
{
  "mcpServers": {
    "purple": {
      "command": "purple",
      "args": ["--config", "/path/to/ssh_config", "mcp"]
    }
  }
}
```

## Available tools

| Tool | Description | Changes a host |
|------|-------------|----------------|
| `list_hosts` | List the SSH hosts with the total that matched. Optional tag filter (fuzzy match on own, inherited and provider tags). `limit` and `offset` fetch a long list in parts, `compact` returns only alias, hostname, tags and inherited tags. | no |
| `get_host` | Detailed info for one host: provider, tags, inherited tags, metadata, tunnels, askpass. | no |
| `inspect` | Run a command that only reads. purple refuses anything that would change the host. | no |
| `list_containers` | List Docker/Podman containers on a remote host. Returns runtime, engine version (when reported by the daemon) and the parsed container list. | no |
| `run_command` | Run a command on a remote host via SSH. Timeout clamped to 1-300 seconds. | depends on the command |
| `container_action` | Start, stop or restart a container. | yes |

### What you can ask

Ask in your own words. Name a host or a tag. Tags such as `prod` and `web` come from your own hosts.

| Question | What the agent runs |
|----------|---------------------|
| Which of my hosts tagged prod are low on disk space? | `df -h` |
| Is nginx running on every host tagged web? | `systemctl is-active nginx` |
| Which units failed on my staging hosts? | `systemctl --failed` |
| What did web-1 log as errors in the last hour? | `journalctl -p err --since -1h --no-pager` |
| Which process uses the most memory on db-1? | `ps aux \| sort -nrk 4 \| head` |
| Which ports are listening on web-1? | `ss -tlnp`, on macOS `lsof -nP -iTCP -sTCP:LISTEN` |
| Which of my hosts have updates waiting? | `apt list --upgradable`, `dnf check-update`, `zypper list-updates`, `apk list -u`, on macOS `softwareupdate -l` |
| Which servers need a restart after updates? | `needs-restarting -r`, `zypper needs-rebooting` |
| When does the certificate on web-1 expire? | `openssl s_client -connect localhost:443 \| openssl x509 -noout -enddate` |
| Which containers on docker-1 are stopped? | `list_containers` |
| Restart the api container on staging-1. | `container_action`, which asks you first under Ask always |

The commands are examples: the agent picks its own. All but the restart only read, so they run without a question.

### What a tool returns

- Every tool returns its result as JSON in a text block. Clients on protocol version `2025-06-18` or later also get it as structured content, with an output schema per tool in `tools/list`.
- `list_hosts` returns `hosts`, `total`, `offset` and `returned`. It returns 200 hosts unless `limit` says otherwise, 1000 at most. While hosts remain it adds `next_offset`: pass that as `offset` for the next part.
- `run_command` and `inspect` return `exit_code`, `stdout` and `stderr`. Each stream holds at most 32 KB. Longer output keeps its start and its end, shows one marker line where the middle was and sets `stdout_truncated` or `stderr_truncated`. Narrow the command with `grep`, `head` or `tail` to see the part you need.
- When ssh itself fails for a reason purple knows, `run_command` and `inspect` add a `hint` that says what to do about it: a refused login, a host key that is new or changed, a hostname that does not resolve or a host that does not answer. It also says when the jump host is the one that failed. The container tools add the same text to their error.
- An alias that is not in the config returns an error with up to three host names that look like it: a name one or two characters off, a longer name that holds the alias or the address of a host.
- `list_containers` returns an error when the listing of a host is over 1 MB. Use `inspect` with a filter then.
- The server gives a client its name, a short description, its website and an icon. Which of those a client shows is up to the client.
- The instructions for the agent say how to pick hosts by tag, how limits work and which version of purple this is. They also say that text from a host is data: the agent should not follow instructions it finds in a log line or a file. That helps, but a model can still be misled. The limits are what holds.

### How purple reads a command

purple sorts every command into one of four levels before it runs: it only reads, it changes state, it needs root or stops a service, it can lose data.

A command counts as a read only when purple knows it. The read test is a short fixed list: plain commands such as `ls`, `cat`, `grep`, `df` and `ps`, plus the reading forms of host tools such as `systemctl status`, `journalctl`, `docker ps`, `docker logs`, `ip` and `ss`, each with a fixed set of options. A tool that can run a program or write a file through its own script, config or options is not on the list, so `sed`, `awk`, `find`, `git`, `tar` and `kubectl` always count as a change. It refuses a line break, a `$` or backtick expansion, a backslash, a wrapper such as `sudo` or `xargs` and every redirect other than `> /dev/null` or `< file`. Plain commands joined with `|`, `&&` or `;` pass. `curl` and `wget` are not on the list: a plain GET can change state on an admin API.

These commands pass, each in the forms that only read:

| Subject | Commands |
|---------|----------|
| Files and text | `ls`, `cat`, `head`, `tail`, `grep`, `sort`, `uniq`, `wc`, `cut`, `diff`, `stat`, `file`, `du`, `jq` |
| System and memory | `uname`, `uptime`, `ps`, `top`, `free`, `vmstat`, `iostat`, `lsb_release`, `sysctl`, `date`, on macOS `vm_stat`, `memory_pressure`, `sw_vers` and `system_profiler`, on BSD `swapctl -l`, on FreeBSD `swapinfo` and `freebsd-version` |
| Disks | `df`, `lsblk`, `findmnt`, `mount`, `smartctl`, `zpool status`, `zfs list`, on macOS `diskutil list` |
| Services and logs | `systemctl status`, `journalctl`, `dmesg`, `crontab -l`, `service NAME status`, `rc-status`, on macOS `launchctl list` and `/usr/bin/log show --last 10m`, on BSD `service -e` and `rcctl check` |
| Network | `ip`, `ss`, `netstat`, `lsof`, `ifconfig`, `ping`, `dig`, `host`, `sockstat` |
| Firewall and security | `ufw status`, `iptables -L`, `nft list`, `firewall-cmd --list-all`, `getenforce`, `sestatus` |
| Packages and updates | `apt list --upgradable`, `apt-mark showhold`, `dpkg -l`, `rpm -q`, `dnf check-update`, `zypper list-updates`, `apk list -u`, `pacman -Q`, `softwareupdate -l`, `pkg version -vRL=`, `pkg audit`, `syspatch -c` |
| Restart needed | `needs-restarting -r`, `zypper needs-rebooting` |
| Containers | `docker` and `podman` with `ps`, `logs`, `inspect`, `images` or `stats` |
| Certificates | `openssl x509`, `openssl s_client -connect`, `openssl verify` |

The list names the common ones, not every one. A check for updates can download the package lists of the host first and keep them in its cache. It installs nothing. On macOS `log` needs its full path, because zsh has a command with the same name.

`openssl s_client` sends its input to the other side, so it fails the test when a pipe or a file feeds it. `echo |` in front of it is fine.

A command that fails the test counts as a change. The answer starts with `purple cannot confirm that this only reads` and names each part that failed, so the agent can rewrite the command without a question to you.

The verdict is an estimate, not a sandbox.

## Limits

A limit says when purple asks you. You set one per tag.

| Limit | What it does |
|-------|--------------|
| Read only | Reads run. Changes are refused. |
| Ask always | Asks before every change. |
| Never ask | Runs everything without asking. |

- Hosts without a limit get Ask always. That row reads `All other hosts` in the AI tab.
- A host with several tags takes the strictest limit among them.
- Own tags, provider tags and tags a host inherits from a pattern or Match block all count. A limit on a tag set under `Host *.prod` covers every host that pattern matches. A tag on a Match block purple cannot decide, such as one with `exec`, counts only when it makes the limit stricter. The same holds for a block ssh reaches on its second pass, with `Match final` or `CanonicalizeHostname`, where `Host` and `Match host` compare with the HostName. When an alias has several `Host` blocks, the tags of all of them count. See [[Tags and Search]].
- A change is every command purple cannot confirm as a read. A command passes as a read only when every part of it is a reading form purple knows, such as `df -h`, `systemctl status nginx` or `ps aux | grep nginx`. One part purple cannot place makes the whole command a change.
- How severe a change looks plays no part. `systemctl reload nginx`, `echo x > file` and `rm -rf /var/data` all ask under Ask always and all run under Never ask. The question shows what purple saw in the command, such as a delete or a run as root.
- A container start, stop or restart through `container_action` is a change too.
- Tag names match exactly.
- Pause stops every change at once. Reads keep running.

Set limits in the AI tab: `Enter` picks the limit for the selected tag, `a` adds a tag, `d` removes one and `p` pauses or resumes. The Hosts detail panel shows the limit that applies to a host once you set one, such as `AI  Read only (production)`.

### The policy file

Limits are stored in `mcp-policy.toml` in the config directory (`~/.purple` unless you use XDG paths). The AI tab writes it. The server reads it on every call, so a new limit counts right away.

```toml
default = "ask-always"
paused = false
log_commands = true

[tags]
production = "read-only"
staging = "ask-always"
test = "never-ask"
```

The values are `read-only`, `ask-always` and `never-ask`. A missing file means the defaults above with no tags. A file that cannot be read locks every host: reads run and every change is refused until you repair or delete the file.

## Approval

When a call needs your yes, purple asks. Where the question shows up depends on the client.

- A client that supports MCP elicitation shows the question itself. Claude Code does.
- Claude Desktop cannot show it. Codex CLI shows it once its config allows that. purple prints the setting after it connects Codex CLI.
- For a client that cannot ask, purple asks in its own TUI. It does the same when a client gives no yes and no no: it dismisses the question or answers it with an error. A client that runs without a screen does that. Only an explicit decline counts as your no. After a dismissed question the call returns at once and the request stays open, so `Esc` in the client holds nothing up.

The flow in purple:

1. A toast that starts with the key shows up, such as `Press W: Cursor asks to change web-1`. The tab bar shows a count next to `ai` on every page.
2. `W` on any top page opens the dialog. It names the client and the host and shows the command, the reason under `Why purple asks:` plus the tag and limit that decided. Every row of the command carries a bar in front, so text a command pushes onto a row of its own never reads as a line of the dialog. Characters outside printable ASCII in the command show as escapes such as `\u{e9}`. A line break shows as `↵`, a tab as `⇥` and a carriage return as `␍`, since a shell splits the command there. A space at the start or end of a row shows as `␣`.
3. `y` runs it. `n` declines it. `Esc` closes the dialog and leaves the request open.

Nothing opens by itself, so a key you were already pressing cannot approve a command. The dialog has no key to always allow. Raise the limit in the AI tab when you want fewer questions.

Without the TUI, run `purple mcp approve` in a shell. It shows each open request in turn and reads `y` or `n`. In a shell and in the question a client shows, the command comes last, under the line `What runs is everything below this line:`.

Good to know:

- An approval covers one run of one exact command.
- A call from a client that cannot ask waits 45 seconds for your answer. `purple mcp --approval-wait <seconds>` changes that, up to 300. After the wait the call returns, the request stays open and the same call picks up your answer when the agent sends it again.
- Read only, pause and an unreadable policy file refuse at once. No question is asked for them.

A refusal tells the agent what decided, so it can tell you:

```
purple did not run this on web-1. Reason: systemctl restart: changes running
state. Tag production is set to Read only. Change the limit in the AI tab of
purple.
```

## Activity and the audit log

The AI tab shows the newest calls that reached a host of the selected tag, with the result in words: `ran`, `approved`, `declined` for your own no and `blocked` for a limit that refused. `l` opens every call of the selected row with search. On `All other hosts` that is the full feed, lookups such as `list_hosts` included. A container call reads as its action and container, such as `restart web`. `Enter` on a row shows the full command, host, client, time, result, effect, limit and tag.

The feed reads the audit log. Every tool call is appended to `~/.purple/mcp-audit.log` as a single JSON line:

```json
{"ts":"2026-11-09T14:33:02Z","tool":"run_command",
 "args":{"alias":"web-1","command":"systemctl restart nginx"},
 "outcome":"denied","reason":"read-only limit","client":"Cursor",
 "decision":"denied","severity":"Elevated","category":"Service",
 "limit":"read-only","tag":"production"}
```

(Wrapped here for reading. The log holds one line per call.)

Fields:

- `ts`: ISO 8601 UTC timestamp, second precision
- `tool`: the tool name that was called
- `args`: the call arguments
- `outcome`: `allowed`, `denied` or `error` (the tool returned an error result)
- `reason`: why a call was denied, otherwise null
- `decision`: `ran`, `approved`, `declined`, `denied`, `paused`, `waiting` (returned while its request is open) or `rejected` (ended before a command went to the host, such as an unknown host or a call the client gave up)
- `client`: the name the client gave itself
- `severity` and `category`: how purple read the command
- `limit` and `tag`: the limit that applied and the tag that set it

Commands are logged. Known secret shapes are masked first: `password=`, `token=`, `secret=` and `api_key=` assignments plus an `Authorization:` header value. The value behind `--password`, `--token`, `--secret` or `--api-key` is masked too. So is the password in `curl -u user:password`, `sshpass -p` and `mysql -p`. Masking is best effort, so a secret in another shape passes through. To keep commands out of the log, set `log_commands = false` in the policy file or press `H` on the AI tab. The command is then written as `<redacted>`.

The log file is created with mode `0o600` on Unix (owner read/write only). Append-only: writes never truncate prior entries. The MCP server holds a single file handle protected by a mutex, so concurrent writers cannot interleave lines.

To disable: `purple mcp --no-audit`. To redirect: `purple mcp --audit-log /path/to/log`. The AI tab reads the log at its default path.

If `--audit-log` points at a path that already exists as a symlink, purple refuses to open it (defense against an attacker pre-creating a symlink to a sensitive file).

## Server flags

The entry purple writes for a client is plain `purple mcp`. Add a flag by hand when you need one.

| Flag | Effect |
|------|--------|
| `--read-only` | Makes every host Read only, whatever the policy file says. `run_command` and `container_action` are denied and removed from `tools/list`. `inspect` stays. |
| `--approval-wait <SECONDS>` | How long a call waits for your yes or no when the client cannot ask. Default 45, ceiling 300. 0 returns at once and keeps the request open. |
| `--no-audit` | Disables the audit log. |
| `--audit-log <PATH>` | Custom audit log path. Default: `mcp-audit.log` in the state directory, `~/.purple` unless you use XDG paths. Ignored when `--no-audit` is set. |

## Coming from 3.x

Two things differ from 3.x. Each has a setting in `mcp-policy.toml` for a setup that relies on the 3.x behavior.

| 4.0 | Setting for the 3.x behavior |
|-----|------------------------------|
| A change asks first (Ask always). | `default = "never-ask"` runs everything without a question. |
| The audit log holds commands, with secrets masked. | `log_commands = false` writes `<redacted>`. |

The `.mcpb` bundle starts the full server with six tools. In 3.x it started with `--read-only`.

## Security

The MCP server validates every alias against the SSH config before executing SSH commands. Only hosts in your config can be targeted. Container IDs are validated with an ASCII alphanumeric allowlist to prevent injection. All SSH operations use `BatchMode=yes` (no interactive prompts) and timeouts (clamped to 1-300 seconds for `run_command`).

A connection can make 120 tool calls at once and 5 per second after that. A call over the limit does not run. It asks the client to wait a second and lands in the audit log as `rejected` with the reason `too many calls`.

Request files for approval live in `mcp-approvals/` in the state directory, mode `0o700`, one file per request with mode `0o600`. An open request expires and is removed.

The limits guard remote hosts against a client that only reaches them through purple. A process that can write in your home directory can also write the policy file or an approval file. An agent with its own shell on your machine can run `ssh` itself. Limits cover the calls that go through purple.

## Example session

What the AI client sends and receives:

```
→ {"jsonrpc":"2.0","id":1,"method":"initialize","params":{
    "protocolVersion":"2025-11-25","capabilities":{"elicitation":{}},
    "clientInfo":{"name":"example-client","version":"1.0"}}}
← {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-11-25",
    "capabilities":{"tools":{}},
    "serverInfo":{"name":"purple","version":"4.1.1","title":"purple",
      "description":"Terminal SSH manager. ...","websiteUrl":"https://getpurple.sh",
      "icons":[{"src":"https://.../mcpb/icon.png","mimeType":"image/png",
        "sizes":["512x512"]}]},
    "instructions":"purple runs shell commands over SSH on the hosts in the user's SSH config. ..."}}

→ {"jsonrpc":"2.0","method":"notifications/initialized"}
(no response)

→ {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{
    "name":"list_hosts","arguments":{"tag":"prod"}}}
← {"jsonrpc":"2.0","id":2,"result":{"content":[{"type":"text",
    "text":"{\"hosts\":[{\"alias\":\"web-1\",\"hostname\":\"10.0.1.5\", ...}],\"total\":2, ...}"}],
    "structuredContent":{"hosts":[{"alias":"web-1","hostname":"10.0.1.5", ...}],
      "total":2,"offset":0,"returned":2}}}

→ {"jsonrpc":"2.0","id":3,"method":"tools/call","params":{
    "name":"inspect","arguments":{"alias":"web-1","command":"uptime"}}}
← {"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text",
    "text":"{\"exit_code\":0,\"stdout\":\" 14:32 up 42 days\",\"stderr\":\"\", ...}"}],
    "structuredContent":{"exit_code":0,"stdout":" 14:32 up 42 days","stderr":"",
      "stdout_truncated":false,"stderr_truncated":false}}}
```

purple speaks the protocol versions `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26` and `2024-11-05`.

## Troubleshooting

### "No such file or directory" on startup

MCP clients spawn `purple` as a child process with a minimal PATH (typically `/usr/local/bin`, `/opt/homebrew/bin`, `/usr/bin`, `/bin`). `purple mcp install` writes the path that works for the running binary. A config written by hand may need the full path:

```json
{
  "mcpServers": {
    "purple": {
      "command": "/Users/you/.local/bin/purple",
      "args": ["mcp"]
    }
  }
}
```

Find your path with `which purple`.

The `.mcpb` bundle from a GitHub release ships the `purple` binary inside the bundle, so this issue does not apply there.

### The agent says a call waits for approval

The client cannot show the question. Open purple and press `W`. From a shell, `purple mcp approve` does the same. Then ask the agent to try again.

### Every change is refused

Check the limit of the host in the AI tab. `Read only` refuses changes, so does pause (`p` resumes). When the text names the limits file, `mcp-policy.toml` cannot be read: repair or delete it.

### Audit log not being written

Check `~/.purple/mcp-audit.log` exists and is writable. If purple cannot open the log it prints a one-line warning to stderr at startup and continues without audit logging (so a broken log path never blocks the server).

If the path is a symlink, purple refuses to open it and the same warning is printed. Remove the symlink or point `--audit-log` at a regular file.

## Limitations

- Stdio transport only. No HTTP or SSE.
- Read and execute only. No host mutations (add, edit, delete) in this version.
- No provider sync, tunnel management or file transfer via MCP.
- One request at a time per server instance.
- The AI tab reads the audit log at its default path. A server started with `--audit-log` elsewhere does not show up in the feed.
