# Helix config (Linux)

Personal Helix editor configuration for Linux. This covers `config.toml` (editor
settings/keymaps), `languages.toml` (per-language LSP/formatter setup), and `themes/`.

## Required external tools

Helix's tree-sitter highlighting/indent works out of the box for every language below.
The tools listed here are only needed for LSP features (diagnostics, completion, hover)
and format-on-save. Status reflects this machine as of the last check.

| Language | Tool | Purpose | Status | Install |
|---|---|---|---|---|
| Rust | `rust-analyzer` | Language server | ✅ Installed | `rustup component add rust-analyzer` |
| Rust | `rustfmt` | Formatter | ✅ Installed | `rustup component add rustfmt` |
| Go | `gopls` | Language server | ✅ Installed | `go install golang.org/x/tools/gopls@latest` |
| Go | `goimports` | Formatter | ❌ Not installed | `go install golang.org/x/tools/cmd/goimports@latest` |
| Python | `ruff` | Language server + formatter | ✅ Installed | `pip install ruff` |
| Markdown | `marksman` | Language server | ❌ Not installed | Your distro's package manager (e.g. `pacman -S marksman`), or download from [the release page](https://github.com/artempyanykh/marksman/releases) |
| Dockerfile | `docker-langserver` | Language server | ❌ Not installed | `npm install -g dockerfile-language-server-nodejs` |
| Docker Compose | `yaml-language-server` | Language server | ❌ Not installed | `npm install -g yaml-language-server` |
| JavaScript/JSX (React) | `typescript-language-server` | Language server | ❌ Not installed | `npm install -g typescript-language-server typescript` |
| JavaScript/JSX (React) | `prettier` | Formatter | ❌ Not installed | `npm install -g prettier` |
| LaTeX | `texlab` | Language server | ❌ Not installed | `cargo install texlab` (or via distro package, e.g. `pacman -S texlab`) |
| LaTeX | `latexindent` | Formatter | ❌ Not installed | Ships with most TeX Live installs; otherwise your distro's `texlive-*` / `perl-latexindent` package |

Go and Node-based tools (`gopls`, `goimports`, the npm-installed language servers)
require the Go toolchain and Node.js/npm to be installed first, and their bin
directories to be on `PATH`:

- Go: `~/go/bin` (or `go env GOPATH`/bin)
- npm global installs: `npm config get prefix` (usually `~/.npm-global` or `/usr/local`)
- Rust/cargo installs: `~/.cargo/bin`

After installing anything, verify with:

```bash
hx --health <language>
```

e.g. `hx --health go`, `hx --health python`, `hx --health dockerfile`, `hx --health jsx`,
`hx --health latex`.

## Clipboard

`config.toml` intentionally does **not** set `clipboard-provider`. Helix auto-detects
the system clipboard on Linux via `xclip`/`xsel` (X11) or `wl-clipboard` (Wayland) —
run `hx --health clipboard` to confirm which provider it picked, and install one of
those tools if it reports none available.
