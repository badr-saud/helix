# Helix config (Windows)

Personal Helix editor configuration for Windows. This covers `config.toml` (editor
settings/keymaps), `languages.toml` (per-language LSP/formatter setup), and `themes/`.

## Required external tools

Helix's tree-sitter highlighting/indent works out of the box for every language below.
The tools listed here are only needed for LSP features (diagnostics, completion, hover)
and format-on-save. Status reflects this machine as of the last check.

| Language | Tool | Purpose | Status | Install |
|---|---|---|---|---|
| Rust | `rust-analyzer` | Language server | ✅ Installed | `rustup component add rust-analyzer` |
| Rust | `rustfmt` | Formatter | ✅ Installed | `rustup component add rustfmt` |
| Go | `gopls` | Language server | ❌ Not installed | `go install golang.org/x/tools/gopls@latest` |
| Go | `goimports` | Formatter | ❌ Not installed | `go install golang.org/x/tools/cmd/goimports@latest` |
| Python | `ruff` | Language server + formatter | ❌ Not installed | `pip install ruff` |
| Markdown | `marksman` | Language server | ❌ Not installed | `scoop install marksman` |
| Dockerfile | `docker-langserver` | Language server | ❌ Not installed | `npm install -g dockerfile-language-server-nodejs` |
| Docker Compose | `yaml-language-server` | Language server | ❌ Not installed | `npm install -g yaml-language-server` |

Go and Node-based tools (`gopls`, `goimports`, the two npm-installed language servers)
require the Go toolchain and Node.js/npm to be installed first, and their bin
directories to be on `PATH`:

- Go: `%USERPROFILE%\go\bin` (or `go env GOPATH`\bin)
- npm global installs: `npm config get prefix` (usually `%AppData%\npm`)

After installing anything, verify with:

```bash
hx --health <language>
```

e.g. `hx --health go`, `hx --health python`, `hx --health dockerfile`.

## Clipboard

`config.toml` intentionally does **not** set `clipboard-provider`. Helix auto-detects
the native Windows clipboard (`hx --health clipboard` should report
`System clipboard provider: windows`). Do not set it to `win32-yank` — that provider
shells out to `win32yank.exe`, which is a WSL-bridging tool and isn't installed here;
setting it silently breaks system-clipboard yank/paste.
