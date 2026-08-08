# anitude's Neovim Config

A modular Neovim configuration built with `lazy.nvim`, featuring LSP support,
fuzzy finding, treesitter-based syntax highlighting, and git integration.

## Dependencies

Before installing, make sure you have the following installed on your system.

| Dependency | Required by | Install (Debian/Ubuntu) |
|---|---|---|
| **Neovim 0.12+** | Everything — native LSP APIs and the treesitter branch used here need a recent version | See [neovim.io/doc/install](https://neovim.io/doc/install/) |
| **git** | Cloning this repo, `lazy.nvim`, `gitsigns.nvim` | `sudo apt install git` |
| **A C compiler** (gcc) | `nvim-treesitter` (compiles parsers) | `sudo apt install build-essential` |
| **Node.js + npm** | Mason installs for `pyright`, `ts_ls`, `jsonls` | `sudo apt install nodejs npm` |
| **ripgrep** | Telescope live grep (`<leader>fg`) | `sudo apt install ripgrep` |
| **A [Nerd Font](https://www.nerdfonts.com/)** (optional) | Icons in `nvim-tree` and the statusline | Download and set as your terminal font |

## Installation

1. Back up your existing config, if you have one:
```bash
   mv ~/.config/nvim ~/.config/nvim.bak
```
2. Clone this repo into the Neovim config directory:
```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git ~/.config/nvim
```
3. Launch Neovim:
```bash
   nvim
```
   On first launch, `lazy.nvim` bootstraps itself and installs all plugins.
   Language servers install automatically shortly after via Mason.

## Key mappings

Leader key: `<Space>`

| Keymap | Action |
|---|---|
| `<leader>ff` | Find files |
| `<leader>fg` | Live grep |
| `<leader>fb` | Find buffers |
| `<leader>e` | Toggle file explorer |
| `gd` | Go to definition |
| `gr` | Find references |
| `K` | Hover documentation |
| `<F2>` | Rename symbol |
| `<F4>` | Code action |
| `]h` / `[h` | Next/previous git hunk |
| `<leader>hs` | Stage git hunk |
| `<leader>hp` | Preview git hunk |

## License

[MIT](LICENSE)
