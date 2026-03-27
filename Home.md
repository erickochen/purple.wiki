# purple

Terminal SSH client with container management, file transfer and cloud sync.

**Stop scrolling through your SSH config. Start searching it.**

Find any server instantly, connect with Enter, manage Docker and Podman containers, transfer files visually and sync from 12 cloud providers. One TUI (terminal user interface) that edits your `~/.ssh/config` directly.

## What is purple?

purple is a free, open-source terminal SSH client and SSH config manager that turns your `~/.ssh/config` (the file OpenSSH uses to store host aliases, connection settings and authentication details) into a searchable, visual interface. Find any host instantly, connect with Enter, manage Docker and Podman containers (the two most common Linux container runtimes), browse remote files side by side and sync servers from twelve cloud providers. One TUI. No context switching.

It reads your existing config, lets you search, filter, tag and connect with a single keystroke, and writes changes back without touching your comments or unknown directives (SSH config options purple doesn't recognize are left as-is). Transfer files visually, run commands across servers and handle SSH passwords automatically. Free, open-source, runs on macOS and Linux.

## Install

```bash
curl -fsSL getpurple.sh | sh
```

See [[Installation]] for all methods (Homebrew, Cargo, from source).

## Quick start

```bash
purple                   # 1. Launch the TUI
                         # 2. Press a to add a host, or I to import from known_hosts
                         # 3. Press S to configure a cloud provider
                         # 4. Press / to search, Enter to connect
```

See [[Getting Started]] for a walkthrough.

## Features

| Feature | Description |
|---------|-------------|
| **Search and connect** | Instant fuzzy search across aliases, hostnames, users, tags and providers. Frecency sorting (a blend of frequency and recency) surfaces most-used hosts |
| **[[Cloud Providers]]** | Sync from AWS EC2, Azure, DigitalOcean, GCP, Hetzner, Linode, OCI, Proxmox VE, Scaleway, Tailscale, UpCloud and Vultr |
| **[[Container Management]]** | Docker and Podman over SSH. No agent, no web UI, no extra ports |
| **[[File Explorer]]** | Dual-pane local/remote file browsing with scp (secure copy over SSH) transfer |
| **[[Command Snippets]]** | Save commands, run on single host, selection or all hosts. Sequential or parallel |
| **[[Password Management]]** | OS Keychain, 1Password, Bitwarden, pass, HashiCorp Vault, custom commands |
| **[[SSH Tunnels]]** | LocalForward, RemoteForward, DynamicForward. TUI and CLI |
| **[[Tags and Search]]** | User tags, provider tags, fuzzy and exact filtering |
| **Round-trip fidelity** | Comments, indentation, unknown directives, CRLF (Windows line endings) and Include files (SSH config files referenced via the `Include` directive) all preserved |

## Additional features

- **Bulk import** from hosts files or `~/.ssh/known_hosts` (press `I`)
- **SSH key management** Browse keys with metadata and host linking (press `K`)
- **Detail panel** Split-pane view with connection info, activity sparkline (a small bar chart showing connection frequency over time), tags, metadata (press `v`)
- **TCP ping** Connectivity check (attempts a TCP connection to the host's SSH port) per host or all at once (press `p` / `P`)
- **Clipboard** Copy SSH command (`y`) or config block (`x`)
- **Atomic writes** Writes to a temp file first, sets permissions to owner-only (chmod 600), then renames into place. This means a crash mid-write never leaves a corrupted config. Automatic backups (last 5)
- **Host key reset** Detects changed host keys, offers to remove and reconnect
- **Auto-reload** Detects external config changes every 4 seconds
- **Self-update** `purple update` or TUI notification badge
- **Shell completions** Tab-completion for commands and arguments in Bash, zsh and fish via `purple --completions`
- **Minimal UI** Monochrome with purple accent. Works in any terminal. Respects [NO_COLOR](https://no-color.org/)

## Navigation

- [[Installation]]
- [[Getting Started]]
- [[Cloud Providers]]
- [[File Explorer]]
- [[Command Snippets]]
- [[Password Management]]
- [[Container Management]]
- [[SSH Tunnels]]
- [[Tags and Search]]
- [[CLI Reference]]
- [[Keybindings]]
- [[FAQ]]
- [[Comparison]]
