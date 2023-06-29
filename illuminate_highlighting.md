## Changing Illimunate highlighting

If you have followed the [illimunate.lua](https://github.com/LunarVim/nvim-basic-ide/blob/master/lua/user/illuminate.lua) to configure your "RRethy/vim-illuminate" plugin also used the same [autocommands](https://github.com/LunarVim/nvim-basic-ide/blob/master/lua/autocommands.lua) including this

```lua
vim.api.nvim_create_autocmd({ "VimEnter" }, {
  callback = function()
    vim.cmd "hi link illuminatedWord LspReferenceText"
  end,
})

```

you might notice when your cursor is on a variable it highlights all references to that within the same buffer, if you want to disable highlight and have underlined instead then you can simply add those autocommand in your autocommand.lua file

```lua
vim.api.nvim_create_autocmd({ "VimEnter" }, {
	callback = function()
		vim.api.nvim_set_hl(0, "illuminatedWord", { fg = "", underline = true })
		vim.api.nvim_set_hl(0, "illuminatedWordRead", { fg = "", underline = true })
		vim.api.nvim_set_hl(0, "illuminatedWordWrite", { fg = "", underline = true })
		vim.api.nvim_set_hl(0, "IlluminatedWordText", { fg = "", underline = true })
	end,
})
```
