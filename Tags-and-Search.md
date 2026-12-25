## Tags

Organize hosts with tags. Tags are stored as SSH config comments (`# purple:tags prod,us-east`).

### User tags vs provider tags

- **User tags** (`# purple:tags`) are yours. Sync never touches them. You control these fully
- **Provider tags** (`# purple:provider_tags`) are synced from cloud providers. Always replaced on sync to match the remote exactly. You can see them but not edit them in the tag bar (they appear as read-only)
- **Inherited tags** come from a pattern block or a Match block that applies to the host. They count in search, filters and grouping. You see them but edit them in the block they come from. See [Inherited tags](#inherited-tags)
- **Provider names** appear as virtual tags (e.g. `digitalocean`, `aws`). These are derived at runtime, not stored in the config
- **`stale`** is a virtual tag for hosts that disappeared from a provider
- **`vault-ssh`** is a virtual tag matching hosts using the HashiCorp Vault SSH secrets engine for certificate signing. See [[Vault SSH Certificates]]
- **`vault-kv`** is a virtual tag matching hosts using the HashiCorp Vault KV secrets engine as a password source. See [[Password Management]]

### How tags are stored

Tags are embedded in your SSH config as comments, directly above or within the host block:

```
Host do-web-1
    HostName 10.0.1.5
    User deploy
    # purple:tags prod,us-east
    # purple:provider_tags web,frontend
    # purple:provider digitalocean:12345
```

This means tags survive manual config edits, are version-controllable and are visible in any text editor.

### Inherited tags

A `# purple:tags` line in a pattern block tags every host the pattern matches:

```
Host bar.example
    HostName bar.example

Host foo.example
    HostName foo.example
    # purple:tags foo

Host *.example
    # purple:tags bar
```

`bar.example` gets `bar`. `foo.example` gets `foo` and `bar`.

A Match block works the same way when purple can tell from the file that it applies. With the OpenSSH `Tag` directive you tag hosts by rule:

```
Host foo.example
    Tag foo:bar

Match tagged foo:*
    # purple:tags bar
```

`foo.example` gets `bar`. See [[Host Patterns]] for how purple reads `Tag` and `Match tagged`.

Inherited tags behave like provider tags:

- They count in search, `tag:` and `tag=` filters, the tag picker, tag grouping and the MCP tag filter
- The host list and the detail panel show them in muted. The **PATTERN MATCH** or **MATCH BLOCK** card names the tags that block gives
- The tag bar shows them as read-only. Saving a host's tags never writes them into the host
- A Match block that only may apply gives no tags. An AI limit is the exception: there such a tag counts when it makes the limit stricter. See [[MCP Server]]

### Tag sanitization

Tag values are sanitized on input: control characters, commas and bidi overrides (Unicode characters that change text direction, sometimes used in spoofing attacks) are stripped, and a max length is enforced.

### Tagging hosts

In the TUI, press `t` to tag the selected host. An inline tag editor appears showing existing tags. Type comma-separated tags and press Enter to save.

### Bulk tagging

Select multiple hosts with `Space` (or `Ctrl+Space`), then press `t` to open the bulk tag editor. The overlay shows all existing user tags with a tri-state checkbox per tag:

- `[x]` add to all selected hosts
- `[ ]` remove from all selected hosts
- `[~]` leave as-is (no change)

Press `Space` on a row to cycle through the three states. The count column (e.g. `2/5`) shows how many selected hosts currently have the tag. An arrow preview (`→ +3`) shows the pending change.

Press `+` to type a new tag name. Enter applies all changes in one write. Esc cancels. After applying, press `u` on the host list to undo the entire operation.

Hosts from Include files are automatically detected and skipped (a warning is shown in the overlay header).

### Tag picker

Press `#` to open the tag picker. Shows all tags with host counts. Select a tag to filter the host list. Close with `q`, `Esc` or `#`.

### Grouping by tag

Press `g` to cycle group modes: ungrouped, provider or tag. In tag mode, the navigation bar at the top shows your most-used tags as tabs. Click or use the group-filter shortcuts to focus on one tag. `Esc` returns to "All". (Note: `Tab` / `Shift+Tab` are reserved for cycling top pages (Hosts, Tunnels, Containers, Keys) and no longer scope the tag filter.)

The group preference is persisted. On next launch your hosts appear in the same grouping.

Search is scoped to the active tab. When a group is selected, `/` filters only within that group. Switch to the All tab first to search all hosts.

## Search

Press `/` to open the search bar. Type to filter hosts instantly. Separate words with spaces to require all of them: `web prod` keeps hosts that match both terms, in any field and in any order.

### What is searched

Search matches across:
- Host alias
- Hostname
- User
- Tags (user and provider)
- Provider name
- Pattern names (e.g. `*.example.com`)

### Search syntax

| Syntax | Behavior |
|--------|----------|
| `web` | Substring match across all fields |
| `web prod` | Multiple terms separated by spaces. Every term must match some field, in any order |
| `tag:web` | Tag filter, substring match (matches `web`, `webserver`, etc.) |
| `tag:web prod` | Tag filter with multiple terms. Every term must match a tag or provider |
| `tag=prod` | Exact tag filter (matches `prod` only, never split on spaces) |
| `tag:stale` | Filter stale hosts |
| `tag:vault-ssh` | Filter hosts using Vault SSH certificate signing |
| `tag:vault-kv` | Filter hosts using Vault KV as password source |

### Search keybindings

| Key | Action |
|-----|--------|
| Type | Filter hosts |
| `Enter` | Connect to selected |
| `Esc` | Cancel search |
| `Tab` / `Shift+Tab` | Next / previous result |

The search footer shows tag syntax hints and a match count (`N of M`).

## Sorting

Press `s` in the host list to cycle sort modes. Press `g` to cycle group modes: ungrouped, group by provider or group by tag. In tag mode, hosts are grouped by their most common tags, shown as tabs in the navigation bar. Sort mode and group preference are persisted in `~/.purple/preferences`.

## Frecency

purple uses frecency scoring (a ranking algorithm that combines how often you connect (frequency) with how recently you connected (recency). A host you use daily ranks higher than one you used 100 times last year). Connection history is stored in `~/.purple/history.tsv` as tab-separated values: alias, last_connected timestamp, total count and a comma-separated list of individual timestamps (last 365 days). A session counts once ssh reached the host, also when the server ends it, for example on a reboot.

The activity sparkline (a miniature bar chart using Unicode block characters to show connection frequency over time) in the detail panel auto-scales based on your connection history. Ranges from 5 days to 1 year. Fewer than 3 connections show a compact text list instead of a sparkline. The sparkline shows dotted baseline characters for empty periods and a midpoint time label for orientation.
