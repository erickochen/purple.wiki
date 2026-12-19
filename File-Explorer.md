Press `F` on any host to open a split-screen file explorer. Your local filesystem on the left, the remote server on the right. Navigate directories, select files and copy them between machines with `Enter`. No more constructing scp paths (like `scp user@host:/var/log/app.log ./`) from memory.

While searching with `/`, letters go into the query, so press `Ctrl+F` on a result instead. `Enter` still connects. Closing the explorer returns to the same results with the same host selected.

## How it works

The file explorer is a dual-pane browser. The local pane uses `std::fs::read_dir()` to list entries. The remote pane runs `ls -lnhAL` over SSH and parses the output to extract file names, sizes, permissions and modification dates. The `-n` flag prints the owner and group as numbers, so names with spaces (common with LDAP or Active Directory) cannot shift the columns. `QUOTING_STYLE=literal` and `TIME_STYLE=locale` keep GNU `ls` on one name and date format, whatever the remote shell exports. The `-A` flag shows hidden files (dotfiles) except `.` and `..`. The `-L` flag dereferences symlinks (symbolic links, shortcuts to other files) so their target type is shown directly (broken symlinks are omitted since they cannot be transferred). The `-h` flag shows human-readable file sizes (e.g. `4.0M` instead of `4194304`).

File transfer uses `scp -F <config_path>` (secure copy, the standard SSH file transfer tool) under the hood, passing your full SSH config so ProxyJump chains (bastion/jump hosts), identity files (SSH keys) and other directives all apply transparently.

`scp` runs with the protocol your OpenSSH client uses by default: SFTP or the older scp protocol. purple asks `scp` which one that is and escapes remote paths to match, so names with spaces, quotes, `$` or `*` transfer as they are. If `scp` does not say, an upload to a folder with such characters in its name stops with a message. Plain folder names work as usual.

## Hosts that ask for something

The listing runs in the background, so `ssh` has no terminal to ask a question on. A host that takes a password and has no source configured opens the password prompt in the TUI; a host that is not in `known_hosts` yet opens the trust dialog first. Answer it and purple lists the directory again. `Esc` leaves the reason in the remote pane so you can read it.

Choosing **this session only** in the prompt keeps the password in memory until you quit purple. Every later listing, transfer and container command on that host reuses it. So the explorer asks once per host, not once per directory.

A refusal from a jump host on the way there opens no dialog. `ssh` names the hop that refused. Only the target's own refusal is one the explorer can answer. The reason stays in the remote pane either way, so `R` retries once you have sorted it out. See [Password Management](Password-Management) for both dialogs.

A host that signs in with a FIDO2 security key opens the **Security Key** prompt instead when its key wants a PIN. Each listing and transfer is a new `ssh` connection, so the key blinks for a touch each time. See [Password Management](Password-Management#security-keys-fido2).

## Sorting

Both panes support three sort modes (cycle with `s`):

- **Name** (default): directories first, then alphabetical (case-insensitive)
- **Date** (newest first): directories first, then by modification time descending
- **Date ascending**: directories first, then by modification time ascending. Unknown dates sort to the end

## Keybindings

| Key | Action |
|-----|--------|
| `Tab` | Switch pane (local / remote) |
| `j` / `k` | Navigate up and down |
| `Enter` | Open directory or copy selected file(s) |
| `Backspace` | Go up one directory |
| `Space` | Select / deselect file |
| `a` | Select all / deselect all |
| `.` | Toggle hidden files |
| `s` | Cycle sort mode (name / date / date asc) |
| `R` | Refresh both panes |
| `PgDn` / `PgUp` | Page down / up |
| `Esc` | Close file explorer |

## Selecting and copying

1. Navigate to the file(s) you want to copy
2. Select with `Space` (or `a` to toggle all)
3. Press `Enter` to initiate the copy
4. A confirmation dialog shows the files and transfer direction before anything moves

You can copy entire directories. Paths are remembered per host so you pick up where you left off the next time you open the explorer for that host.

## State tracking

The explorer tracks several pieces of state per session:

- **Active pane**: which side has focus (local or remote)
- **Selected files**: independent selection sets for local and remote
- **Paths per host**: stored in memory so opening the explorer again restores your last position
- **Connection recording**: the first remote navigation is recorded in connection history (once per session)

## Performance tip

Each directory navigation opens a new SSH connection to run `ls`. Listings run with `ControlMaster=no` and `ControlPath=none`, the same as snippets, so each one stays isolated from persistent connections and multiplexing settings in your config do not apply to them.
