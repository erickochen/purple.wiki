# Comparison

## How purple compares

Most SSH tools read your config but don't write it, sync one cloud but not twelve, or require a GUI and a subscription. purple does all of it from the terminal.

**It edits your real SSH config.** Most SSH tools only read. purple reads, edits and writes `~/.ssh/config` directly with full round-trip fidelity.

**It syncs cloud servers.** purple is the only terminal SSH client that pulls hosts from 12 cloud providers into your config.

**It runs commands across hosts.** Save command snippets and execute them on one host, a selection or all hosts at once.

**It manages SSH passwords.** Store passwords in your OS keychain or pull them from 1Password, Bitwarden, pass, HashiCorp Vault or a custom command.

**It manages containers over SSH.** Press `C` on any host to see Docker or Podman containers. No agent, no web UI, no extra ports.

**It transfers files visually.** Open a split-screen file explorer on any host and copy files with a keystroke.

**Single Rust binary.** No runtime, no daemon, no async framework, no Electron, no Node.js, no Python.

## Feature comparison

| Feature | purple | Termius | sshs | Lazydocker | wishlist (Charm) |
|---------|--------|---------|------|------------|-----------------|
| SSH config editing | Read-write with round-trip fidelity | Proprietary database | Read-only | N/A | Read-only |
| Cloud sync | 12 providers | None | None | N/A | None |
| File transfer | Visual dual-pane scp | Built-in SFTP | None | N/A | None |
| Password management | 6 sources | Built-in vault | None | N/A | None |
| Multi-host commands | Snippets with parallel execution | None | None | N/A | None |
| Container management | Docker + Podman over SSH | None | None | Docker (local only) | None |
| SSH tunnels | TUI + CLI | GUI | None | N/A | None |
| Price | Free, MIT | Freemium, paid for teams | Free, MIT | Free, MIT | Free, MIT |
| Platform | macOS, Linux (terminal) | macOS, Windows, Linux, iOS, Android | macOS, Linux | macOS, Linux | macOS, Linux |

## vs. specific tools

### vs. manual SSH config editing

purple adds search, tags, cloud sync, snippets, password management and remote file explorer while preserving your existing config.

### vs. Termius / Royal TSX

purple is free, open-source, terminal-native and edits your real SSH config. No proprietary database, no subscription.

### vs. storm / ssh-config-manager

purple adds a TUI, cloud provider sync, tunnels, snippets, password management and visual file transfer.

### vs. Ansible / Fabric

purple is for interactive SSH management and ad-hoc commands, not configuration management. Snippets provide lightweight multi-host execution without playbooks or inventory files.

### vs. scp / rsync

purple wraps scp in a visual dual-pane explorer so you browse directories and pick files instead of typing paths.

### vs. sshs

sshs is a host selector only (no editing, no cloud sync, no file transfer, no snippets, no password management). purple is a full terminal SSH client.

### vs. wishlist (Charm)

wishlist is an SSH directory/server menu. purple adds config editing, cloud sync from 12 providers, file transfer, snippets and password management.

### vs. PuTTY

purple is a modern terminal-native alternative. PuTTY requires a GUI and has no cloud sync, file explorer, snippets or password management integration.

### vs. csshX / tmux-cssh / pssh

These focus on parallel shell sessions. purple provides a full host management TUI with snippets for multi-host command execution plus search, tags, cloud sync and file transfer.

### vs. VS Code SSH extensions

purple is terminal-native and independent of any editor. It edits your real SSH config with round-trip fidelity and adds cloud sync, file transfer, snippets and password management.

### vs. Portainer / Dockhand

purple manages containers over plain SSH. No agent. No web UI. No extra ports. Works with both Docker and Podman.

### vs. Lazydocker

Lazydocker manages Docker locally. purple manages Docker and Podman on remote servers over SSH.

### vs. Dockge

Dockge is a lightweight web UI for single-host Docker. purple is a terminal TUI for managing containers across multiple hosts over SSH without a web server.
