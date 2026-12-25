## Multi-alias Host lines

OpenSSH lets you list several aliases on one `Host` line so they share directives. purple supports these as first-class:

```
Host web-01 web-01.prod web01.internal
    HostName 10.30.1.5
    User deploy
```

You see each alias as its own row in the host list with the same shared settings. Edit or rename from any alias and purple keeps the line intact. Delete one alias and the surviving aliases stay on the line, with their shared directives untouched. The delete confirm dialog spells out which sibling aliases will survive so you know exactly what stays.

Per-host Vault SSH certificate roles and Vault HTTP endpoints scope themselves per alias automatically, keeping shared lines clean.

## What are host patterns?

SSH configs support wildcard `Host` blocks that apply settings to groups of hosts. For example:

```
Host *.example.com
    User admin
    IdentityFile ~/.ssh/id_example

Host 10.30.0.*
    User debian
    ProxyJump bastion

Host *
    ServerAliveInterval 60
```

These pattern blocks use SSH glob syntax to match against the alias typed on the command line. purple displays them in a dedicated **Patterns** group at the bottom of the host list, separate from concrete hosts.

## Pattern syntax

| Syntax | Meaning | Example |
|--------|---------|---------|
| `*` | Any sequence of characters | `*.example.com` matches `web.example.com` |
| `?` | Any single character | `server-?` matches `server-1` but not `server-10` |
| `!pattern` | Negation (exclude matches) | `*.example.com !internal.example.com` |
| Space-separated | Multiple patterns | `prod staging` matches either |

Patterns are separated by spaces, not commas. `Host *.dev *.staging` matches two patterns. `Host *.dev,*.staging` is treated as a single literal string and won't match anything useful.

Brackets are plain characters, as in OpenSSH. `server-[0-9]` matches only a host that is literally named `server-[0-9]`.

Negation patterns only exclude. A `Host` line with only negation patterns (like `!prod !staging`) never matches anything on its own.

## Managing patterns in the TUI

| Key | Action |
|-----|--------|
| `A` | Add a new pattern |
| `e` | Edit selected pattern |
| `d` | Delete selected pattern |
| `c` | Clone pattern |

When adding a pattern, the form requires a wildcard character or multiple space-separated hosts. Hostname is optional for patterns (unlike concrete hosts).

Tags you set in the pattern form reach every host the pattern matches. See [[Tags and Search]]. The form has no Password Source and no Vault SSH fields: those belong to a single host.

Patterns from included files (via `Include` directives) are displayed but cannot be edited. Edit them in the source file.

## Detail panel

Press `v` to open the detail panel. When a pattern is selected, the detail panel groups the pattern's directives into per-category cards, the same way a host's own settings are grouped:

- **Directives**, split into **Connection**, **Authentication**, **Proxy & Jump**, **Forwarding**, **Host Keys**, **Crypto**, **Session**, **Keepalive**, **Multiplexing**, **Environment** and **Logging** cards. Each card appears only when the pattern sets a directive in that category, and anything unrecognized lands in an **Other** card so nothing is hidden.
- **Tags** assigned to the pattern
- **Matches** listing all concrete hosts whose alias matches the pattern

When a concrete host is selected, the detail panel shows a **PATTERN MATCH** section at the bottom. This lists all pattern blocks that match the host, with their directives. This helps you understand which settings are inherited from wildcard blocks.

## Search and filtering

Patterns are included in search results. Type `/` and search by pattern name. Tag filtering works too:

- `tag:internal` substring-matches pattern tags
- `tag=internal` exact-matches pattern tags

The search counter shows combined host and pattern results.

## Tags

Patterns support user tags, stored the same way as host tags:

```
Host 10.30.0.*
    User debian
    # purple:tags internal,vpn
```

Pattern tags appear in the tag picker and contribute to tag counts. Every host the pattern matches inherits them. See [[Tags and Search]].

## Inherited directives

When a pattern block defines ProxyJump, User, IdentityFile or Port, matching hosts inherit those values. A value the host sets itself wins. The host list, the detail panel and the health check use an inherited port. The host list shows the ↗ indicator for hosts with an inherited (or own) ProxyJump.

When editing a host, inherited values appear as dimmed placeholders with their source pattern. For example, if `Host *` sets `ProxyJump gateway`, an empty ProxyJump field shows `gateway  ← *` in muted text. The value is not stored on the host. Typing a value overrides the inheritance. Clearing the field restores the placeholder. A port works the same way: an empty Port field shows `2222  ← *.prod`. A port you type, 22 included, is stored on the host.

Clone (`c`) copies inherited values into the new host as own values so the clone is self-contained.

### ProxyJump picker suggestions

When you press `Space` on the ProxyJump field, the picker lists every other host in your config. Hosts likely to be jump hosts are promoted into a **Suggestions** section at the top, separated by a thin divider from the rest which stays alphabetical. Ranking is based on three signals: how often the host is already used as a ProxyJump elsewhere, whether the alias or hostname contains a jump-host keyword (`jump`, `bastion`, `gateway`, `proxy`, `gw`), and whether the host shares the last two domain labels with the host you are editing. Top three suggestions at most. With no signals the list is purely alphabetical.

### Self-referencing loop detection

When a pattern like `Host *` defines `ProxyJump gateway`, the host `gateway` itself also matches that pattern. SSH would try to route gateway through itself, creating an infinite loop.

purple detects this and warns you:

- The ↗ indicator turns red in the host list
- The detail panel ROUTE section shows a loop warning with a fix hint
- The edit form shows the inherited ProxyJump in red with a suggested fix

The fix is to exclude the jump host from the pattern using negation: `Host * !gateway`.

## Match blocks

`Match` blocks apply settings when conditions hold, for example `Match host *.prod user root`. purple lists them in a **Match blocks** group below the patterns. Each row shows the conditions as written.

Select a row and press `v`. The detail panel shows the conditions, the directives grouped by category, **MATCHES** (hosts the block certainly applies to) and **MAY MATCH** (hosts where purple cannot tell). Match blocks are read-only in the TUI: `e`, `d` and `c` explain that you edit them in your config file. purple never rewrites them.

On a host, the detail panel shows a **MATCH BLOCK** card for every block that applies or may apply, one line per condition:

| Verdict | Meaning |
|---------|---------|
| `yes` | The config file alone proves it |
| `not checked here` | It depends on your machine, your network or the ssh command line |
| `runs a command, not checked here` | An `exec` condition. purple never runs it |

purple checks `all`, `originalhost`, `host`, `user` and `tagged` from the file. `host` compares against the HostName known at that point in the file with `%h` filled in. Without a HostName it compares against the alias. Host names compare without regard to case, as ssh does. `user` needs a User set above the block.

`tagged` compares against the host's `Tag`, as ssh does:

- A host has one tag: the first `Tag` line ssh reads for it. That can be in its own block, a pattern block, a Match block that applies or above the first `Host` line
- The `Tag` line has to sit above the `Match tagged` line
- The argument is a pattern list, so `tagged web,db-*` and `tagged !db,*` work. Tags compare with case
- `tagged ""` matches a host without a tag
- A tag given with `ssh -P` is not in the file, so purple does not see it

Everything else is not checked, `final` and `canonical` included, because ssh only reads those blocks in a later pass. A block with a condition that is certainly false does not show on that host.

An `Include` belongs to the `Host` or `Match` block it sits in, also below a blank line. ssh reads the included file only while that block applies to the host. purple follows that. An `Include` above the first block counts for every host.

Settings from a block where every condition is `yes` are inherited the same way pattern settings are. The edit form shows them as placeholders with `Match <conditions>` as the source. A block that may apply shows its settings dimmed with the note `Applies only when every criterion matches.` The host itself shows the settings ssh uses when that condition fails. When a block that applies sits above the host and sets the same HostName, User, Port, ProxyJump or ProxyCommand as the host, the card notes that the block wins. ssh keeps the first value it reads.

A `# purple:tags` line in a block that applies tags the host. The card lists those tags in a `Tags` row. See [[Tags and Search]].

`ssh -G <alias>` prints the configuration ssh really uses, every Match condition included. It also runs any `exec` command in your config.

## How patterns work in SSH

SSH processes `Host` blocks in config order (first match wins for each directive). A wildcard block like `Host *` applies to every connection, but only for directives not already set by an earlier, more specific block.

purple matches patterns against the **alias** (the name typed on the command line), not the resolved hostname. This follows OpenSSH behavior. A pattern like `Host 10.30.0.*` only applies to hosts whose alias matches (e.g. `Host 10.30.0.5`), not to hosts with a matching hostname (e.g. `Host myserver` with `Hostname 10.30.0.5`).
