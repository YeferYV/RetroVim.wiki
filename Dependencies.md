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
| less                                                                                | a pager required by bat                           |
| [lf](https://github.com/gokcehan/lf)                                                | terminal file manager                             |
| libarchive-tools                                                                    | provides `bsdtar` to extract zip                  |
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

| Neovim dependency                                                                             | Description                                      |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| [supermaven-nvim](https://github.com/supermaven-inc/supermaven-nvim)                          | AI suggestions (`:SupermavenStop` to disable it) |
| [flash.nvim](https://github.com/folke/flash.nvim)                                             | search with labels                               |
| [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)                                   | edit/preview git changes                         |
| [mason.nvim](https://github.com/williamboman/mason.nvim)                                      | LSP/linter/formatter binary installer            |
| [mini.nvim](https://github.com/echasnovski/mini.nvim)                                         | library of 40+ independent Lua modules           |
| [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)                                    | default configurations for LSP                   |
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)                         | required by nvim-treesitter-textobjects          |
| [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Syntax aware text-objects                        |
| [lazyvim](https://github.com/LazyVim/LazyVim)                                                 | neovim IDE                                       |

## Modules used which are part of mini.nvim extension

| Module           | Description                              | Overview                                                                                 | Details                                                                                  |
| ---------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| mini.ai          | Extend and create `a`/`i` textobjects    | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-ai.md)          | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-ai.txt)          |
| mini.align       | Align text interactively                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-align.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-align.txt)       |
| mini.base16      | Base16 colorscheme creation              | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-base16.md)      | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-base16.txt)      |
| mini.bracketed   | Go forward/backward with square brackets | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-bracketed.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-bracketed.txt)   |
| mini.comment     | Comment lines                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-comment.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-comment.txt)     |
| mini.completion  | Completion and signature help            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-completion.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-completion.txt)  |
| mini.cursorword  | Autohighlight word under cursor          | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-cursorword.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-cursorword.txt)  |
| mini.extra       | Extra 'mini.nvim' functionality          | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-extra.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-extra.txt)       |
| mini.files       | Navigate and manipulate file system      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-files.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-files.txt)       |
| mini.indentscope | Visualize and work with indent scope     | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-indentscope.md) | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-indentscope.txt) |
| mini.misc        | Miscellaneous functions                  | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-misc.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-misc.txt)        |
| mini.operators   | Text edit operators                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-operators.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-operators.txt)   |
| mini.pairs       | Autopairs                                | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pairs.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-pairs.txt)       |
| mini.pick        | Pick anything                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pick.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-pick.txt)        |
| mini.splitjoin   | Split and join arguments                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-splitjoin.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-splitjoin.txt)   |
| mini.surround    | Surround actions                         | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-surround.md)    | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-surround.txt)    |
