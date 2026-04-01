## Tags

Organize hosts with tags. Tags are stored as SSH config comments (`# purple:tags prod,us-east`).

### User tags vs provider tags

- **User tags** (`# purple:tags`) are yours. Sync never touches them. You control these fully
- **Provider tags** (`# purple:provider_tags`) are synced from cloud providers. Always replaced on sync to match the remote exactly. You can see them but not edit them in the tag bar (they appear as read-only)
- **Provider names** appear as virtual tags (e.g. `digitalocean`, `aws`). These are derived at runtime, not stored in the config
- **`stale`** is a virtual tag for hosts that disappeared from a provider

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

### Tag sanitization

Tag values are sanitized on input: control characters, commas and bidi overrides (Unicode characters that change text direction, sometimes used in spoofing attacks) are stripped, and a max length is enforced.

### Tagging hosts

In the TUI, press `t` to tag the selected host. An inline tag editor appears showing existing tags. Type comma-separated tags and press Enter to save.

### Tag picker

Press `#` to open the tag picker. Shows all tags with host counts. Select a tag to filter the host list. Close with `q`, `Esc` or `#`.

### Grouping by tag

Press `g` to cycle group modes. The third mode opens a tag picker where you select a user tag to group by. Hosts with that tag appear under a group header. Hosts without the tag appear at the top. This lets you organize hosts by product, environment, team or any other criteria you tag them with.

When grouped, navigate to a group header and press Enter to collapse/expand it. Collapsed groups show ▶, expanded groups show ▼. The collapse state is saved between sessions.

The group preference is persisted. On next launch your hosts appear in the same grouping.

## Search

Press `/` to open the search bar. Type to filter hosts instantly.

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
| `web` | Fuzzy search across all fields |
| `tag:web` | Fuzzy tag filter (matches `web`, `webserver`, etc.) |
| `tag=prod` | Exact tag filter (matches `prod` only) |
| `tag:stale` | Filter stale hosts |

### Search keybindings

| Key | Action |
|-----|--------|
| Type | Filter hosts |
| `Enter` | Connect to selected |
| `Esc` | Cancel search |
| `Tab` / `Shift+Tab` | Next / previous result |

The search footer shows tag syntax hints and a match count (`N of M`).

## Sorting

Press `s` in the host list to cycle sort modes. Press `g` to cycle group modes: ungrouped, group by provider or group by tag. When switching to tag grouping a picker shows all user tags. Select one and hosts with that tag are grouped under a header. Sort mode and group preference are persisted in `~/.purple/preferences`.

## Frecency

purple uses frecency scoring (a ranking algorithm that combines how often you connect (frequency) with how recently you connected (recency). A host you use daily ranks higher than one you used 100 times last year). Connection history is stored in `~/.purple/history.tsv` as tab-separated values: alias, last_connected timestamp, total count and a comma-separated list of individual timestamps (last 365 days).

The activity sparkline (a miniature bar chart using Unicode block characters to show connection frequency over time) in the detail panel auto-scales based on your connection history. Ranges from 5 days to 1 year. Fewer than 3 connections show a compact text list instead of a sparkline. The sparkline shows dotted baseline characters for empty periods and a midpoint time label for orientation.
