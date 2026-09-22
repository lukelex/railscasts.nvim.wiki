# Integrations

Railscasts uses semantic highlight links so integrations inherit the same visual
hierarchy as Neovim's core UI.

## Terminal buffers and external terminals

Loading Railscasts assigns Neovim's `terminal_color_0` through
`terminal_color_15` values. Embedded `:terminal` buffers therefore use the same
ANSI language as the Kitty, WezTerm, and Alacritty profiles.

To use Kitty externally, download
[`extras/kitty.conf`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/kitty.conf)
and include it from `kitty.conf`:

```conf
include railscasts.conf
```

For WezTerm, load [`extras/wezterm.lua`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/wezterm.lua) into `config.colors`. For Alacritty, import [`extras/alacritty.toml`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/alacritty.toml) from `alacritty.toml`. Both use the same ANSI mapping as Neovim and Kitty.

## Lualine

```lua
require("lualine").setup({
  options = { theme = "railscasts" },
})
```

The active mode segment follows the Railscasts mode language: green normal,
orange insert, cyan visual, yellow replace, and red command.

## Indentation

No configuration is needed for legacy IndentBlankLine groups or ibl v3 groups.

## UI plugins

No Railscasts-specific plugin configuration is needed. Supported groups include:

- Snacks, mini.nvim, Trouble, nvim-notify, bufferline, and nvim-dap-ui
- Diffview, vim-fugitive, dressing.nvim, nvim-navic, dropbar, and treesitter-context
- rainbow-delimiters, aerial.nvim, outline.nvim, neogit, neotest, and fzf-lua
- nvim-cmp, Blink, GitSigns, Neo-tree, Oil, WhichKey, Lazy, Noice, and render-markdown

Plugin UI should be loaded before applying the colorscheme so Railscasts can set
the final semantic links. Supported plugins also inherit high-contrast,
transparent, and dimmed-inactive behavior.
