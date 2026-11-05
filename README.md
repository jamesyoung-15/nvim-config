# My Neovim Config

My nvim configs for my personal Linux machines and MacOS work laptop.

Currently still learning and experimenting, trying to slowly move off of VSCode. Using [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) as starting point.

## Pre-reqs

Below packages need to be installed on system. Most of these are from kickstart.nvim config:

- nvim
- git
- ripgrep
- fd-find
- tree-sitter
- unzip
- gcc
- make
- pip (for LSP)

Optionally:

- nerdfont w/ icons (if not using, modify init.lua to not use icon)

## Setup

Symlink this repo to `~/.config/nvim`, eg:

```bash
ln -s <this-repo-path> ~/.config/nvim
```

Then open `nvim` which should install relevant plugins and lsp/formatters. 

