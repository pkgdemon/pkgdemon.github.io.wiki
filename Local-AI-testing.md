### Installation of the server used for the model using Mac Studio M5 Max base model

```
brew install incoai/tap/splash
```

### Installing the model and serving the model to the entire network

For 36GB of memory or less

```
splash serve --model splash/incoai/Qwen3.8-27B-Splash --max-cache-disk 20GB --host 0.0.0.0 --port 8000 --allowed-host mac-studio.local
```

Fore more than 36G of memory

```
splash serve --model splash/incoai/Qwen3.8-27B-Splash --host 0.0.0.0 --port 8000 --allowed-host mac-studio.local
```


* The `--max-cache-disk 20GB` setting was necessary since 48GB is the actual recommended for the model, 36GB will work but this resolves any warnings that memory might not be available when needed.

<img width="100%" alt="Screenshot 2026-10-02 at 11 09 45 PM" src="https://github.com/user-attachments/assets/7e04ca51-81d8-4718-a190-f0db740c26f8" />

### Configuring OpenCode to connect

edit `~/.config/opencode/opencode.jsonc`

```
{
  "$schema": "https://opencode.ai/config.json",
  "model": "splash/incoai/Qwen3.8-27B-Splash",
  "provider": {
    "splash": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Splash (mac-studio)",
      "options": {
        "baseURL": "http://mac-studio.local:8000/v1"
      },
      "models": {
        "mlx-community/Qwen3.8-27B-4bit": {
          "name": "Qwen3.8-27B (Splash, mac-studio)",
          "reasoning": true,
          "interleaved": {
            "field": "reasoning_content"
          },
          "limit": {
            "context": 256000,
            "output": 32768
          }
        }
      }
    }
  }
}
```

<img width="100%" alt="Screenshot-2026-10-02-231139" src="https://github.com/user-attachments/assets/24d43981-d785-44a6-a123-6528fc58f5e2" />

Special `.tmux.conf` needed for copy paste to properly work if using tmux

```
# Use vi-style keybindings in copy mode
setw -g mode-keys vi

# Copy selected text to the macOS clipboard using pbcopy
bind-key -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "pbcopy"
bind-key -T copy-mode-vi MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "pbcopy"
```
