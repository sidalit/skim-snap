<div align="center">

<img src="snap/gui/skim.png" alt="skim logo" width="128" />

# skim

**Fuzzy finder for the terminal**

[![skim](https://snapcraft.io/skim/badge.svg)](https://snapcraft.io/skim)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [skim](https://github.com/skim-rs/skim), an interactive fuzzy finder written in Rust.

</div>

---

## Getting Started

<a href="https://snapcraft.io/skim"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install skim
git log --oneline | skim
```

The upstream command is `sk`. To use that name, as the upstream documentation and shell bindings do, create an alias:

```bash
sudo snap alias skim sk
sk --preview 'cat {}' --multi
```

## Configure

skim reads its defaults from the environment, as upstream documents:

| Variable | Purpose | Default |
| --- | --- | --- |
| `SKIM_DEFAULT_COMMAND` | Command run when nothing is piped in | `find .` |
| `SKIM_DEFAULT_OPTIONS` | Options added to every invocation | Unset |

For the CTRL-T, CTRL-R and ALT-C key bindings, create the `sk` alias first, then add one line to your shell startup file:

```bash
eval "$(sk --shell bash --shell-bindings)"          # ~/.bashrc
source <(sk --shell zsh --shell-bindings)           # ~/.zshrc
sk --shell fish --shell-bindings | source           # ~/.config/fish/config.fish
```

Bash completion for `skim` and the `sk` alias is installed with the snap.

For `/media` or `/mnt`, connect `sudo snap connect skim:removable-media`.

## Limitations

- `SKIM_DEFAULT_COMMAND`, `--cmd`, `--preview` and `execute(...)` bindings run with `sh` inside the snap. Only the base system's tools, such as `find`, `grep`, `sed`, `cat` and `ls`, are available; host programs such as `fd`, `rg`, `bat` or `git` are not. Pipe their output into skim instead: `fd --type f | sk`. The shell key bindings already run their listing command on the host.
- Inside those commands `$HOME` points to `~/snap/skim/current`, and `/tmp` is private to the snap.
- Hidden files and directories directly under your home, such as `~/.config`, are inaccessible to skim. When run from your home, the default `find .` skips them.
- `--tmux` and `--zellij` popups are unsupported: they need the host multiplexer and its socket.
- `--listen` and `--remote` only work between skim processes of this snap, and the socket name must start with `snap.skim.`, for example `sk --listen snap.skim.main`. The default name `sk` is refused.

## Build

```bash
git clone https://github.com/sidalit/skim-snap.git
cd skim-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/skim-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/skim-rs/skim/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/skim-snap/blob/main/LICENSE).
