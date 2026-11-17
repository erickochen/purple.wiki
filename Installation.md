## Quick install (recommended)

```bash
curl -fsSL getpurple.sh | sh
```

Works on macOS and Linux. Downloads the latest release, verifies the checksum and installs the binary. The installer does not call the GitHub API, so it also works on networks where many people share one IP address.

To install a specific release, set `PURPLE_VERSION` (with or without the leading `v`):

```bash
curl -fsSL getpurple.sh | PURPLE_VERSION=1.2.3 sh
```

## Homebrew (macOS)

```bash
brew install erickochen/purple/purple
```

Update with `brew upgrade purple`.

## Cargo

Cargo is the Rust package manager. The crate name is `purple-ssh` (the name `purple` was taken on crates.io). The binary is still called `purple`.

```bash
cargo install purple-ssh
```

Update with `cargo install purple-ssh` (overwrites the existing binary).

## Nix

Nix and NixOS users can install via the flake:

```bash
nix profile install github:erickochen/purple
```

A development shell with Rust, `cargo-audit` and `cargo-deny` is also available:

```bash
nix develop github:erickochen/purple
```

Update by running the install command again or via your flake update workflow.

If you import this flake as an input in a NixOS configuration, pin its `nixpkgs` to your own to avoid pulling in a second nixpkgs evaluation:

```nix
inputs.purple = {
  url = "github:erickochen/purple";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

## Arch Linux (AUR)

Three flavours are available on the AUR:

- `purple-bin` is the prebuilt binary, fastest install.
- `purple` compiles from the release tarball.
- `purple-git` is rolling and builds from master HEAD.

Install with an AUR helper:

```bash
paru -S purple-bin
yay -S purple-bin
```

`aura`, `pikaur` and any other AUR helper work the same way. Without a helper, build manually:

```bash
git clone https://aur.archlinux.org/purple-bin.git
cd purple-bin
makepkg -si
```

Update with the same command. The `-git` flavour rebuilds against current `master` on every update.

## From source

```bash
git clone https://github.com/erickochen/purple.git
cd purple && cargo build --release
```

The binary is at `target/release/purple`.

## Claude Desktop (.mcpb bundle)

For Claude Desktop users who only need the MCP server (not the TUI), download the latest `.mcpb` from the [GitHub releases page](https://github.com/erickochen/purple/releases/latest) and double-click to install. The bundle starts the full server with six tools. Commands that only read run right away. See [[MCP Server]] for details.

This is independent of the regular install paths above. Before a change purple asks you. Claude Desktop cannot show that question. You answer it with `W` in the TUI or with `purple mcp approve`, so install purple as well when the assistant should change hosts.

## Updating

```bash
purple update                                              # curl installs: downloads and replaces binary
brew upgrade purple                                        # Homebrew
cargo install purple-ssh                                   # Cargo
nix profile upgrade github:erickochen/purple               # Nix
paru -S purple-bin                                         # Arch Linux (AUR), or: yay -S purple-bin
```

The TUI shows an update notification badge when a new version is available. The badge shows the first changelog bullet as a headline. Next to it comes the update step for your install: `run purple update`, the Homebrew command, the cargo command or `update with Nix`. Run `purple update` to see the full release notes.

## Shell completions

Generate completions for your shell:

```bash
purple --completions bash > /etc/bash_completion.d/purple
purple --completions zsh > ~/.zfunc/_purple
purple --completions fish > ~/.config/fish/completions/purple.fish
```

## Requirements

- macOS or Linux (Windows via WSL)
- A terminal emulator with ANSI escape code support (Ghostty, iTerm2, Terminal.app, Alacritty, kitty, WezTerm, Warp, Windows Terminal via WSL). purple is developed and tested primarily on Ghostty
- System `ssh` binary (purple uses your installed OpenSSH, it does not bundle its own SSH implementation)
