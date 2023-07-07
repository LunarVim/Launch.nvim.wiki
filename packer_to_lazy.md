## Why did you switch from [packer.nvim](https://github.com/wbthomason/packer.nvim) to [lazy.nvim](https://github.com/folke/lazy.nvim)

1. Performance: Lazy by default is faster than packer

2. Lazy loading: Only loading plugins when required increases startup performance

3. Breakage: With Packer a single error can cause the config to break

4. Portability: With our setup you can write a single file, drop it into the [`user`](https://github.com/LunarVim/nvim-basic-ide/tree/master/lua/user) folder, and it will automatically install and configure the plugin without having to edit the [`init.lua`](https://github.com/LunarVim/nvim-basic-ide/blob/master/init.lua)

5. Support: As of writing this guide (02/05/2023). The last merge to master was done on 01/11/2023
