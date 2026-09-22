# Integrations

Railscasts uses semantic highlight links so integrations inherit the same visual
hierarchy as Neovim's core UI.

## Terminal buffers and external terminals

Loading Railscasts assigns Neovim's `terminal_color_0` through
`terminal_color_15` values. Embedded `:terminal` buffers therefore use the same
ANSI language as the Kitty, WezTerm, Alacritty, Ghostty, Windows Terminal, and
iTerm2 profiles.

To use Kitty externally, download
[`extras/kitty.conf`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/kitty.conf)
and include it from `kitty.conf`:

```conf
include railscasts.conf
```

For WezTerm, load [`extras/wezterm.lua`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/wezterm.lua) into `config.colors`. For Alacritty, import [`extras/alacritty.toml`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/alacritty.toml) from `alacritty.toml`. Ghostty users can include [`extras/ghostty.conf`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/ghostty.conf); Windows Terminal users can add [`extras/windows-terminal.json`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/windows-terminal.json) to `schemes`; and iTerm2 users can import [`extras/iterm2.itermcolors`](https://raw.githubusercontent.com/lukelex/railscasts.nvim/main/extras/iterm2.itermcolors) as a color preset. Every profile uses the same ANSI mapping as Neovim and Kitty.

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
