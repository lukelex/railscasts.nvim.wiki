# Installation

Railscasts supports Neovim 0.9.5 and later.

## Native packages

Clone into a Neovim `pack/*/start` directory:

```sh
git clone https://github.com/lukelex/railscasts.nvim.git \
  ~/.local/share/nvim/site/pack/plugins/start/railscasts.nvim
```

On Windows PowerShell:

```powershell
git clone https://github.com/lukelex/railscasts.nvim.git `
  "$env:LOCALAPPDATA\nvim-data\site\pack\plugins\start\railscasts.nvim"
```

## lazy.nvim

```lua
{
  "lukelex/railscasts.nvim",
  priority = 1000,
  config = function()
    vim.cmd.colorscheme "railscasts"
  end,
},
```

## vim-plug

```vim
Plug "lukelex/railscasts.nvim"
```

## Activate the theme

```lua
vim.cmd.colorscheme "railscasts"
```

Or in Vimscript:

```vim
colorscheme railscasts
```

Configure options before activating the colorscheme. See [Configuration](Configuration).
