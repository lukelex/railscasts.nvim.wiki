# Health Check

Run this after loading Railscasts:

```vim
:checkhealth railscasts
```

The check reports:

- Whether the running Neovim version meets the 0.9.5 minimum
- Whether `termguicolors` is enabled
- The active Railscasts setup options and invalid surface combinations
- Whether Neovim's ANSI terminal colors match the active Railscasts palette

If the ANSI palette differs, reload the colorscheme after calling
`require("railscasts").setup()`.
