## Installation

Put these files in `~/.config/nvim/`. On macOS, install Neovim 0.12 or later
and the tools for the features you use:

```bash
brew install neovim git ripgrep tree-sitter-cli
xcode-select --install # If the Apple Command Line Tools are not installed
```

Git fetches plugins, ripgrep powers search, and the Tree-sitter CLI and C
compiler build syntax parsers. The Apple Command Line Tools also provide
`make` for Telescope's native sorter.

Open Neovim and run `:Lazy sync` to install plugins. Run `:TSUpdate` to
update Tree-sitter parsers.

### Language servers

Mason installs the configured language servers when Neovim starts. Use
`:Mason` to check their status, or run `:MasonInstall <package>` to install
one by name. Install the build runtimes that the packages need and make them
available on Neovim's `PATH`:

```bash
brew install go fnm python ruby rustup
fnm install --lts
rustup default stable
```

Initialize fnm in your shell and select an installed Node version before
launching Neovim. Mason uses npm for several servers, Python for Python LSP,
and RubyGems for Ruby LSP.

| Languages | Mason package names |
| --- | --- |
| Bash, Dockerfile, Vimscript | `bash-language-server`, `dockerfile-language-server`, `vim-language-server` |
| Go, Rust, Zig | `gopls`, `rust-analyzer`, `zls` |
| HTML, JavaScript/TypeScript, JSON | `html-lsp`, `typescript-language-server`, `json-lsp` |
| Lua, Markdown, Python, Ruby | `lua-language-server`, `marksman`, `python-lsp-server`, `ruby-lsp` |
| Dagger, Helm, Terraform | `cuelsp`, `helm-ls`, `terraform-ls`, `tflint` |
| TOML, YAML | `taplo`, `yaml-language-server` |

For standalone CUE projects, install the separate `cue lsp` server with
`brew install cue`. For Helm work, install the `helm` CLI with
`brew install helm`.

### Optional features

- The terminal monitor uses `htop`: `brew install htop`.
- The feed reader uses Pandoc. Its plugin build runs `brew install pandoc`;
  you can also run that command directly.
- Go debugging and standard-library lookup install Delve and `stdsym` through
  plugin build hooks. To install them manually:

  ```bash
  go install github.com/go-delve/delve/cmd/dlv@latest
  go install github.com/lotusirous/gostdsym/stdsym@latest
  ```

- The fzf plugin installs its binary through its build hook. Image previews
  use `ttyimg`, installed by `:NeoImg Install`, and require a terminal that
  supports the Kitty graphics protocol. For document previews, install
  LibreOffice with `brew install --cask libreoffice` and put `soffice` on
  your `PATH`.

For tools installed with `go install`, put `GOBIN` (or `$(go env GOPATH)/bin`
when `GOBIN` is unset) on your `PATH`.

## Screenshots

Opening neovim you'll see the traditional screen + you can see the which-key
plugin is available:

> \[!TIP\]
> The `<leader>` key is `\`.\
> A single `<leader>` is for "searching".\
> A double `<leader>` is for other types of actions.\
> See the which-key output for each to understand what's available.

![](./screenshots/1.png)

LSP support for Go and Rust + custom lualine implementation + breadcrumb trail
in the winbar:

![](./screenshots/2.png)

A mini-map can be activated via key mapping:

![](./screenshots/3.png)

A traditional file structure navigation is available + LSP diagnostics shown:

![](./screenshots/4.png)

An AST navigation view for the symbols in the file is available:

![](./screenshots/5.png)

Telescope is used heavily for searching for all sorts of data:

![](./screenshots/6.png)

The quickfix workflow is also improved via a plugin:

![](./screenshots/7.png)

## Directory Structure

```
.
├── after
│   ├── ftplugin
│   │   └── *.vim
│   └── syntax
│       └── *vim
├── ftdetect
│   └── *.vim
├── init.lua
├── lua
│   ├── autocommands.lua
│   ├── commands.lua
│   ├── custom
│   │   └── example
│   │       └── *.lua
│   ├── highlights.lua
│   ├── mappings.lua
│   ├── plugins
│   │   ├── *.lua
│   ├── quickfix.lua
│   └── settings.lua
├── spell
│   ├── en.utf-8.add
│   └── en.utf-8.add.spl
└── syntax
    └── qf.vim
```

### ftdetect

Determines the filetype of a buffer when it's first opened.

- Global: `$VIMRUNTIME/ftdetect/<filetype>.vim` or `*.lua`.
- User-defined: `~/.config/nvim/ftdetect/<filetype>.vim` or `*.lua`

> \[!NOTE\]
> `ftdetect` doesn’t have an `after/` equivalent because once the filetype is
> set, it doesn't need to be adjusted again.

### ftplugin

Configures buffer-local settings after the filetype is detected and set by
ftdetect.

- Global: `$VIMRUNTIME/ftplugin/<filetype>.vim` or `*.lua`.
- User-defined: `~/.config/nvim/ftplugin/<filetype>.vim` or `*.lua`.
- After defined: `~/.config/nvim/after/ftplugin/<filetype>.vim` or `*.lua`.

> \[!NOTE\]
> Files in `/after/ftplugin/` are sourced after the regular `ftplugin` files.
> This allows overriding or extending previous filetype configurations without
> directly modifying them.

### spell

The `spell/` directory stores custom spelling dictionaries for different
languages or locales. It allows you to add custom words to the spellchecker
without modifying Neovim’s default spell files.

- `en.utf-8.add`: This is the plain-text list of additional words you’ve added
  to the spellchecker.
- `en.utf-8.add.spl`: This is the compiled spell file generated from the `.add`
  file, which helps speeds up spellchecking.

> \[!TIP\]
> Hover over a misspelled word and press `zg` to add it to the custom
> dictionary. The word gets saved to `~/.config/nvim/spell/en.utf-8.add`.
> Alternatively, type `z=` to see suggestions.

<!---->

> \[!TIP\]
> An optional (but recommended) step is to compile the spell file:\
> `mkspell ~/.config/nvim/spell/en.utf-8.add`

### syntax

The `syntax/*.vim` or `*.lua` files define syntax highlighting rules for
different filetypes.

- Global: `$VIMRUNTIME/syntax/<filetype>.vim` or `*.lua`.
- User-defined: `~/.config/nvim/syntax/<filetype>.vim` or `*.lua`.
- After defined: `~/.config/nvim/after/syntax/<filetype>.vim` or `*.lua`.

### after

When you install plugins with `lazy.nvim` (or `packer`, `vim-plug`, etc.), those
plugins typically place their configuration files in:

```plain
~/.local/share/nvim/lazy/<plugin-name>/
```

These plugin files live in the global runtime path (`$VIMRUNTIME`) and are
sourced automatically by Neovim.

Files in `/after/` are sourced after plugin files, allowing you to:

- Override plugin settings (like buffer options, keymaps).
- Add extra configurations that build on top of the plugin’s defaults.
- Fix incompatibilities between plugins or conflicts in configuration.

As an example, when configuring an LSP server, you would have your setup code
in:

```plain
~/.config/nvim/lua/plugins/lsp.lua
```

While adding any LSP specific modifications into:

```plain
~/.config/nvim/after/plugin/lsp.lua
```

So `.setup()` calls configure plugins globally, whereas `ftplugin` is
filetype-specific. If you place `.setup()` in `ftplugin/`, it will only run when
a file of that type is opened, which can lead to incomplete or missing
configurations.

## Linters and Formatters

Tools configured for `nvim-lint` and `conform.nvim` in
`lua/plugins/lint-and-format.lua`.

### Homebrew

Install the Homebrew tools for the file types you work with:

```bash
brew install \
  actionlint \
  checkmake \
  codespell \
  dockerfmt \
  eslint_d \
  gawk \
  get-woke/tap/woke \
  gofumpt \
  golangci-lint \
  jq \
  js-beautify \
  jsonlint \
  ruff \
  shellcheck \
  spectral-cli \
  taplo \
  tflint \
  tidy-html5 \
  trivy \
  vacuum \
  yamllint \
  yq \
  zig
```

> [!NOTE]
> The configured `terraform_fmt` formatter calls `terraform`. Install it with
> `brew install hashicorp/tap/terraform`. To use OpenTofu instead, run
> `brew install opentofu` and switch the formatter to `tofu_fmt`.

### Other Package Managers

Certain tools are unavailable via Homebrew or require ecosystem-specific
plugins:

#### Go (`go install`)

```bash
go install fillmore-labs.com/scopeguard@latest
go install golang.org/x/tools/cmd/goimports@latest
go install github.com/incu6us/goimports-reviser/v3@latest
```

#### Node (`npm`)

```bash
npm install -g alex markdownlint-cli fixjson
```

`markdownlint-cli` provides the `markdownlint` executable. With fnm, global
npm packages belong to the selected Node version. If Markdown linting reports
`ENOENT` after you change the default version, reinstall the tools there:

```bash
fnm exec --using=default npm install -g alex markdownlint-cli fixjson
```

If a project selects a different Node version, install the tools under that
version too. Reopen Neovim and run
`:echo [exepath('alex'), exepath('markdownlint')]` to confirm it can find both.

#### Python (`pipx`)

`mdformat` requires plugins for GitHub Flavored Markdown and frontmatter:

```bash
pipx install mdformat
pipx inject mdformat mdformat-gfm
pipx inject mdformat mdformat-frontmatter
```

#### Ruby (`gem`)

```bash
gem install htmlbeautifier
```

#### Rust (`rustup`)

```bash
rustup component add clippy rustfmt
```

#### Built-in

- `bash`: macOS built-in (`/bin/bash`) or `brew install bash`
- `zsh`: macOS built-in (`/bin/zsh`)
- `xmllint`: macOS built-in via `libxml2` (`/usr/bin/xmllint`)
