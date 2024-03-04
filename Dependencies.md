
## `source .zshrc` installs the following packages in `~/.local/share/sixelrice`

| apt/pacman Dependencies                                                             | Description                                       |
| :---------------------------------------------------------------------------------- | :------------------------------------------------ |
| [bat](https://github.com/sharkdp/bat)                                               | pager with syntax highlighting                    |
| curl                                                                                | to download dependencies                          |
| file                                                                                | to detect file type and preview it in lf          |
| [fzf](https://github.com/junegunn/fzf)                                              | fuzzy finder                                      |
| [fzf-tab](https://github.com/Aloxaf/fzf-tab)                                        | zsh completion selection menu with fzf            |
| ghostscript                                                                         | required by mpv-pdf                               |
| git                                                                                 | to download neovim plugins                        |
| gcc/g++                                                                             | to compile neovim treesitter                      |
| [imagemagick](https://github.com/ImageMagick/ImageMagick)                           | for screenshots and pdf-to-image                  |
| [lazygit](https://github.com/jesseduffield/lazygit)                                 | git UI in the terminal                            |
| less                                                                                | a pager required by bat                                   |
| [lf](https://github.com/gokcehan/lf)                                                | terminal file manager                             |
| libarchive-tools                                                                    | provides `bsdtar` to extract zip                                    |
| libglib2.0-bin                                                                      | provides `gio open` to open file with default GUI |
| [libsixel](https://github.com/saitoha/libsixel)                                     | to show graphics in the terminal                  |
| locales                                                                             | locales for zsh-autosuggestions                   |
| make                                                                                | to compile neovim treesitter                      |
| [mpv](https://github.com/mpv-player/mpv)                                            | multimedia player                                 |
| [mpv-pdf](https://github.com/jgreco/mpv-pdf)                                        | pdf support for mpv                               |
| [mpv-gallery-view](https://github.com/occivink/mpv-gallery-view)                    | gallery view like sxiv                            |
| [neovim](https://github.com/neovim/neovim)                                          | text editor (neovim version 0.9 required)         |
| pipewire-pulse                                                                      | for audio                                         |
| poppler                                                                             | required by mpv-pdf                               |
| [ripgrep](https://github.com/BurntSushi/ripgrep)                                    | search text in files                              |
| [starship](https://github.com/starship/starship/)                                   | shell prompt                                      |
| sudo                                                                                | to initialize nix-daemon if installed in docker   |
| xclip                                                                               | to copy/paste                                     |
| zsh                                                                                 | shell                                             |
| [zellij](https://github.com/zellij-org/zellij)                                      | terminal multiplexer                              |
| [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)             | zsh suggestions                                   |
| [zsh-fast-syntax-highlighting](https://github.com/zdharma/fast-syntax-highlighting) | zsh syntax highlighting                           |
| [zsh-vi-mode](https://github.com/jeffreytse/zsh-vi-mode)                            | zsh vi-mode with cursor shape for vim-modes       |

## sixelrice's neovim's configs automatically installs the following extension when you open nvim

| Neovim Dependencies                                                                           | description                                                                                     |
| :-------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------- |
| [alpha-nvim](https://github.com/goolord/alpha-nvim)                                           | startup greeter                                                                                 |
| [bufferline.nvim](https://github.com/akinsho/bufferline.nvim)                                 | buffer line                                                                                     |
| [catppuccin](https://github.com/catppuccin/nvim.git)                                          | colorscheme                                                                                     |
| [cmp-buffer](https://github.com/hrsh7th/cmp-buffer)                                           | nvim-cmp source for buffer words                                                                |
| [cmp-cmdline](https://github.com/hrsh7th/cmp-cmdline)                                         | nvim-cmp source for vim's cmdline                                                               |
| [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp)                                       | nvim-cmp source for neovim's built-in language server client                                    |
| [cmp-path](https://github.com/hrsh7th/cmp-path)                                               | nvim-cmp source for filesystem paths.                                                           |
| [cmp_luasnip](https://github.com/saadparwaiz1/cmp_luasnip)                                    | luasnip completion source for nvim-cmp                                                          |
| [codeium.nvim](https://github.com/Exafunction/codeium.vim)                                    | autocompletes your code with AI                                                                 |
| [dressing.nvim](https://github.com/stevearc/dressing.nvim)                                    | improve the default vim.ui interfaces                                                           |
| [flash.nvim](https://github.com/folke/flash.nvim)                                             | navigate your code with search labels                                                           |
| [friendly-snippets](https://github.com/rafamadriz/friendly-snippets)                          | snippets collection for a set of different programming languages                                |
| [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)                                   | git decorations                                                                                 |
| [indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim)               | adds indentation guides to all lines (including empty lines)                                    |
| [lazy.nvim](https://github.com/folke/lazy.nvim)                                               | plugin manager                                                                                  |
| [lspsaga.nvim](https://github.com/glepnir/lspsaga.nvim)                                       | floating UI for LSP                                                                             |
| [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim)                                  | statusline                                                                                      |
| [luasnip](https://github.com/L3MON4D3/LuaSnip)                                                | snippet engine                                                                                  |
| [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim)                  | bridges mason.nvim with nvim-lspconfig                                                          |
| [mason.nvim](https://github.com/williamboman/mason.nvim)                                      | install and manage LSP servers, DAP servers, linters and formatters                             |
| [mini.nvim](https://github.com/echasnovski/mini.nvim)                                         | library of 30+ independent Lua modules                                                          |
| [neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim)                               | file explorer                                                                                   |
| [neoconf.nvim](https://github.com/folke/neoconf.nvim)                                         | manage global and project-local settings                                                        |
| [neodev.nvim](https://github.com/folke/neodev.nvim.git)                                       | plugin development with signature help, docs & completion for the nvim lua API                  |
| [noice.nvim](https://github.com/folke/noice.nvim)                                             | replaces the UI for `messages`, `cmdline` and the `popupmenu`.                                  |
| [none-ls.nvim](https://github.com/nvimtools/none-ls.nvim)                                     | inject LSP diagnostics, code actions and formatters                                             |
| [nui.nvim](https://github.com/MunifTanjim/nui.nvim)                                           | UI Component Library                                                                            |
| [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)                                               | a completion engine                                                                             |
| [nvim-colorizer.lua](https://github.com/NvChad/nvim-colorizer.lua)                            | color highlighter (supports css, tailwind)                                                      |
| [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)                                    | Configs for the Nvim LSP client                                                                 |
| [nvim-material-icon-v3](https://github.com/Allianaab2m/nvim-material-icon-v3)                 | material icons for neotree/bufferline/statusbar                                                 |
| [nvim-neoclip.lua](https://github.com/AckslD/nvim-neoclip.lua)                                | Clipboard manager with telescope integration                                                    |
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)                         | syntax highlighting                                                                             |
| [nvim-notify](https://github.com/rcarriga/nvim-notify.git)                                    | A fancy, configurable, notification manager                                                     |
| [nvim-spectre](https://github.com/nvim-pack/nvim-spectre.git)                                 | A search panel for neovim                                                                       |
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)                         | syntax highlighting                                                                             |
| [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Syntax aware text-objects, select, move, swap, and peek support                                 |
| [nvim-ts-autotag](https://github.com/windwp/nvim-ts-autotag)                                  | Use treesitter to **autoclose** and **autorename** html tag                                     |
| [nvim-ufo](https://github.com/kevinhwang91/nvim-ufo)                                          | folding with treesitter and lsp aware                                                           |
| [nvim-various-textobjs](https://github.com/chrisgrieser/nvim-various-textobjs)                | text objects based on regex                                                                     |
| [nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons)                           | icons with colors required by neotree/bufferline                                                |
| [plenary.nvim](https://github.com/nvim-lua/plenary.nvim)                                      | lua functions required by telescope                                                             |
| [poimandres.nvim](https://github.com/olivercederborg/poimandres.nvim)                         | colorscheme                                                                                     |
| [project.nvim](https://github.com/ahmedkhalf/project.nvim)                                    | project management with telescope support                                                       |
| [promise-async](https://github.com/kevinhwang91/promise-async)                                | port Promise Async from JavaScript to Lua, required by nvim-ufo                                 |
| [scope.nvim](https://github.com/tiagovla/scope.nvim)                                          | scopes buffers to tabs cleaning up tabline plugins like                                         |
| [smart-splits.nvim](https://github.com/mrjones2014/smart-splits.nvim)                         | intuitive split pane management that uses a mental model of left/right/up/down                  |
| [statuscol.nvim](https://github.com/luukvbaal/statuscol.nvim)                                 | configurable 'statuscolumn' and click handlers                                                  |
| [tailwindcss-colorizer-cmp.nvim](https://github.com/roobert/tailwindcss-colorizer-cmp.nvim)   | add vs-code-style TailwindCSS color hints to the `nvim-cmp` completion menu.                    |
| [telescope-file-browser.nvim](https://github.com/nvim-telescope/telescope-file-browser.nvim)  | file browser extension for telescope.nvim                                                       |
| [telescope-fzf-native.nvim](https://github.com/nvim-telescope/telescope-fzf-native.nvim)      | fzf extension for telescope.nvim                                                                |
| [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)                            | extendable fuzzy finder over lists                                                              |
| [textobj-word-column.vim](https://github.com/coderifous/textobj-word-column.vim)              | word-based column text-object                                                                   |
| [todo-comments.nvim](https://github.com/folke/todo-comments.nvim.git)                         | highlight and search for todo comments like `TODO`, `HACK`, `BUG`                               |
| [toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim)                                 | manage multiple terminal windows                                                                |
| [tokyonight.nvim](https://github.com/folke/tokyonight.nvim)                                   | colorcheme                                                                                      |
| [trouble.nvim](https://github.com/folke/trouble.nvim.git)                                     | pretty list for showing diagnostics, references, telescope results, quickfix and location lists |
| [vim-columnmove](https://github.com/machakann/vim-columnmove)                                 | implements several keymappings to move cursor in vertical direction                             |
| [vim-illuminate](https://github.com/RRethy/vim-illuminate)                                    | highlights word under the cursor using either LSP, Tree-sitter or regex                         |
| [vim-startuptime](https://github.com/dstein64/vim-startuptime.git)                            | viewing `nvim` startup event timing information                                                 |
| [vim-textobj-user](https://github.com/kana/vim-textobj-user)                                  | plugin to create text objects, required by textobj-word-column.vim                              |
| [vim-visual-multi](https://github.com/mg979/vim-visual-multi)                                 | multiple virtual cursors                                                                        |
| [which-key.nvim](https://github.com/folke/which-key.nvim)                                     | displays a popup with possible keybindings                                                      |

## Modules used which are part of mini.nvim extension

| mini.nvim Modules used | Description                              | Overview                              | Details                               |
| ---------------------- | ---------------------------------------- | ------------------------------------- | ------------------------------------- |
| mini.ai                | Extend and create `a`/`i` textobjects    | [README](readmes/mini-ai.md)          | [Help file](doc/mini-ai.txt)          |
| mini.align             | Align text interactively                 | [README](readmes/mini-align.md)       | [Help file](doc/mini-align.txt)       |
| mini.bracketed         | Go forward/backward with square brackets | [README](readmes/mini-bracketed.md)   | [Help file](doc/mini-bracketed.txt)   |
| mini.bufremove         | Remove buffers                           | [README](readmes/mini-bufremove.md)   | [Help file](doc/mini-bufremove.txt)   |
| mini.comment           | Comment lines                            | [README](readmes/mini-comment.md)     | [Help file](doc/mini-comment.txt)     |
| mini.files             | Navigate and manipulate file system      | [README](readmes/mini-files.md)       | [Help file](doc/mini-files.txt)       |
| mini.indentscope       | Visualize and work with indent scope     | [README](readmes/mini-indentscope.md) | [Help file](doc/mini-indentscope.txt) |
| mini.map               | Window with buffer text overview         | [README](readmes/mini-map.md)         | [Help file](doc/mini-map.txt)         |
| mini.operators         | Text edit operators                      | [README](readmes/mini-operators.md)   | [Help file](doc/mini-operators.txt)   |
| mini.pairs             | Autopairs                                | [README](readmes/mini-pairs.md)       | [Help file](doc/mini-pairs.txt)       |
| mini.sessions          | Session management                       | [README](readmes/mini-sessions.md)    | [Help file](doc/mini-sessions.txt)    |
| mini.splitjoin         | Split and join arguments                 | [README](readmes/mini-splitjoin.md)   | [Help file](doc/mini-splitjoin.txt)   |
| mini.surround          | Surround actions                         | [README](readmes/mini-surround.md)    | [Help file](doc/mini-surround.txt)    |
| mini.trailspace        | Trailspace (highlight and remove)        | [README](readmes/mini-trailspace.md)  | [Help file](doc/mini-trailspace.txt)  |
