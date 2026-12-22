purple monitors SSH tunnels live in the terminal, down to the exact app behind each connection: every LocalForward, RemoteForward and DynamicForward across all your hosts in one sortable list with current throughput, channel activity, connected clients and uptime. Unlike raw `ssh -L` runs, a forward is never a black box: you see what moves through it while it moves. Manage tunnels (encrypted connections that forward network traffic between ports on different machines) from the TUI or CLI. Active tunnels run as background `ssh -N` processes and are cleaned up on exit.

## Tunnels page

Press `Tab` from the Host List to open the Tunnels page. Every tunnel directive across all your hosts shows up in one list, sorted by most recently started by default. Active tunnels show a green dot, current throughput, uptime and a live detail panel on the right.

| Key | Action |
|-----|--------|
| `j` / `k` | Navigate |
| `Enter` | Start / stop selected tunnel |
| `a` | Add tunnel (opens host picker, then tunnel form) |
| `e` | Edit selected tunnel |
| `d` | Delete selected tunnel |
| `s` | Cycle sort (most recent / alphabetical by host) |
| `/` | Search by alias or forward (`bind → remote` or `bind → any` for SOCKS) |
| `Tab` / `Shift+Tab` | Switch back to Hosts page |

### Detail panel

Whenever the cursor lands on an active tunnel, a detail panel opens on the right. It shows:

- **Roster:** every client process using the tunnel right now, with PID, source port, age, current bps and a sparkline of recent throughput. The responsible app (Ghostty, Safari, Chrome, DataGrip) is shown when the OS reports it
- **Swimlane:** every channel opened or closed in the last 20 seconds, with duration markers for closed channels and live indicators for open ones. Direct channels (`L` / `R`) and dynamic channels (`D` for SOCKS) are colour-coded
- **Counters:** uptime, peak concurrent channels, total opens, current rx and tx in bytes per second, peak rx and tx

The roster and swimlane only surface events and sockets actually observed on the wire, so motion always implies live data.

## Per-host overlay

Press `T` on any host in the Host List to open the per-host tunnel overlay. From here you can add, edit, delete and start/stop tunnels for that one host.

| Key | Action |
|-----|--------|
| `j` / `k` | Navigate |
| `Enter` | Start / stop tunnel |
| `a` | Add tunnel |
| `e` | Edit tunnel |
| `d` | Delete tunnel |
| `PgDn` / `PgUp` | Page down / up |
| `?` | Help |
| `q` / `Esc` | Back |

Hosts with active tunnels appear green in the host list. The host detail panel also shows configured tunnels for the selected host.

The dedicated Tunnels page is reached with `Tab` from the Host List. `Tab` cycles forward through all four top pages (Hosts -> Tunnels -> Containers -> Keys -> Hosts); `Shift+Tab` cycles backward.

## Tunnel types

The tunnel form lets you choose between three types using `Space` to cycle:

- **LocalForward** (`L`): Forwards a local port to a remote destination. For example, `L:8080:localhost:80` lets you visit `localhost:8080` in your browser and the traffic arrives at port 80 on the remote server. Common use: accessing a remote database or web app that only listens on localhost
- **RemoteForward** (`R`): The reverse. Forwards a remote port to a local destination. Traffic hitting the remote port is tunneled back to your machine. Common use: exposing a local development server to a remote host
- **DynamicForward** (`D`): SOCKS proxy (a general-purpose proxy that routes any TCP traffic through the remote host). Creates a local SOCKS5 proxy. Common use: browsing the web through a remote server's network

## How tunnels work

When you start a tunnel, purple launches `ssh -F <config_path> -N -- <alias>` as a background process. The `-N` flag tells SSH not to execute a remote command (just forward ports). The tunnel process runs with `stdin` set to null and `stderr` piped for error detection.

Tunnel processes run in their own process group (a Unix mechanism that isolates them from purple's signal handling) so they don't receive purple's signals. This means `Ctrl+C` in the TUI doesn't kill your tunnels.

When you connect to a host that already has an active tunnel, purple adds `-o ClearAllForwardings=yes` to the SSH command to prevent "Address already in use" errors from duplicate port bindings.

## Tunnel rules in your config

Tunnel rules are stored as standard SSH config directives (`LocalForward`, `RemoteForward`, `DynamicForward`). These are native OpenSSH options, not purple-specific. This means they are visible in any text editor, work with the `ssh` command directly and survive manual config edits.

A host can sit on a shared line such as `Host web db` and have a block of its own. purple lists the tunnels of both, the way ssh applies both. A new tunnel goes on the host's own block. An edit changes the line where the tunnel stands, so a tunnel on a shared line stays there for the other hosts on it. A tunnel from an included file is shown but edited in that file.

The parser supports multiple formats:
- `port host:port` (standard)
- `bind_addr:port host:port` (with bind address)
- `[ipv6_addr]:port host:port` (bracketed IPv6)
- Dynamic forwards: just `port` or `bind_addr:port`

## Cleanup

Active tunnels are cleaned up automatically when purple exits or panics (via Rust's `Drop` trait, a mechanism that runs cleanup code when a value goes out of scope). Tunnels are also cleaned up when purging stale hosts (after a successful config write). The tunnel process is polled periodically to detect if it has terminated unexpectedly.

## Password integration

Tunnels support the same askpass mechanism as regular connections. If a host has a password source configured, purple sets the SSH_ASKPASS environment variables for the tunnel process so it can authenticate automatically.

A host that signs in with a FIDO2 security key and wants its PIN opens a **Security Key** prompt when the tunnel starts. Enter the PIN and purple starts the tunnel again with it. See [Password Management](Password-Management#security-keys-fido2).

## CLI alternative

The CLI provides the same functionality for scripting:

```bash
purple tunnel list                              # list all tunnels
purple tunnel list myserver                     # list tunnels for a host
purple tunnel add myserver L:8080:localhost:80  # add local forward
purple tunnel remove myserver L:8080:localhost:80
purple tunnel start myserver                    # start tunnel (Ctrl+C to stop)
```

The CLI format uses `TYPE:LOCAL_PORT:REMOTE_HOST:REMOTE_PORT`:

- `L:8080:localhost:80` - local forward: local port 8080 to remote localhost:80
- `R:9090:localhost:3000` - remote forward: remote port 9090 to local localhost:3000
- `D:1080` - dynamic forward (SOCKS proxy) on local port 1080
