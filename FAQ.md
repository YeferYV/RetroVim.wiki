
### conflicting keybindings with zellij
  * `ctrl+g` to toggle zellij keybindings

### mpv-sixel doesn't render inside zellij
  * disable autostart zellij by deleting (or commenting out) the line `[[ -z $ZELLIJ ]] && exec zellij` in `~/.zshrc`