```
# Use vi-style keybindings in copy mode
setw -g mode-keys vi

# Copy selected text to the macOS clipboard using pbcopy
bind-key -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "pbcopy"
bind-key -T copy-mode-vi MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "pbcopy"
```

Helpful for being able to copy/paste from tmux sessions