# Plugins

Plugins installed via `vim.pack` (see `nvim-pack-lock.json` for pinned versions).

## UI / Core UX

- **guess-indent.nvim** - Detects tabs vs spaces and indent width from the file's existing content
- **gitsigns.nvim** - Shows added/changed/removed lines in the sign column, plus git hunk actions
- **which-key.nvim** - Popup listing available keymaps after pressing a prefix key (e.g. `<space>`)
- **tokyonight.nvim** - tokyonight colorscheme
- **rose-pine.nvim** - rose-pine colorscheme
- **todo-comments.nvim** - Highlights `TODO`, `FIXME`, `NOTE`, etc. in comments
- **mini.nvim** - Collection of small modules, only these are enabled:
  - `mini.ai` - Extra text objects, e.g. `va)`, `ci'`, `yinq` (inside next quote)
  - `mini.surround` - Add/delete/replace surrounding brackets and quotes (`sa`, `sd`, `sr`)
  - `mini.statusline` - The status line at the bottom
  - `mini.icons` - File type icons (only when `have_nerd_font` is true)

## Search & Navigation

- **telescope.nvim** - Fuzzy finder for files, text (live grep), help, keymaps, LSP symbols, etc.
- **plenary.nvim** - Lua utility library that Telescope depends on
- **telescope-fzf-native.nvim** - Faster fuzzy matching for Telescope (only built if `make` exists)
- **telescope-ui-select.nvim** - Uses Telescope for Nvim's selection menus, like LSP code actions
- **nvim-tree.lua** - VSCode-style file explorer sidebar, toggled with `<leader>e` (replaces the built-in netrw)

## LSP

- **nvim-lspconfig** - Ready-made configs (command, filetypes, root markers) for language servers
- **mason.nvim** - Installs language servers and tools into Nvim's data directory, independent of the system
- **mason-lspconfig.nvim** - Maps lspconfig server names to Mason package names (e.g. `lua_ls` -> `lua-language-server`)
- **mason-tool-installer.nvim** - Auto-installs everything in the `servers` table / `ensure_installed` list
- **fidget.nvim** - Shows LSP progress (indexing, loading) in the bottom corner

## Formatting

- **conform.nvim** - Runs formatters on `<leader>f` or on save, falls back to the language server's formatter

## Autocomplete & Snippets

- **blink.cmp** - Completion menu (accept with `<C-y>` under the `default` keymap preset)
- **LuaSnip** - Snippet engine used by blink.cmp to expand snippets from language servers

## Treesitter

- **nvim-treesitter** - Installs Treesitter parsers, used for syntax highlighting and indentation
