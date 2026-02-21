# ghostty-config

Personal [Ghostty](https://ghostty.org) terminal configuration.

## Features

- **Font**: JetBrainsMono Nerd Font with ligatures and icon height adjustment
- **Theme**: Catppuccin (Latte for light mode, Mocha for dark mode), follows system setting
- **Shell integration**: Full zsh integration — prompt tracking, sudo wrapper, dynamic title, SSH env forwarding
- **Cursor**: Bar style, no blink
- **Window**: Slight transparency, comfortable padding, working directory in subtitle
- **Behaviour**: Auto copy-on-select, URL linking, large scrollback (10 MB)

## Install

Managed by [dev-machine-setup](https://github.com/A1DS19/dev-machine-setup) via Ansible.

To apply manually:

```sh
mkdir -p ~/.config/ghostty
ln -sf "$PWD/config" ~/.config/ghostty/config
```

## Keybindings

| Key              | Action             |
| ---------------- | ------------------ |
| `Ctrl+Shift+T`   | New tab            |
| `Ctrl+Shift+W`   | Close tab/split    |
| `Ctrl+Tab`       | Next tab           |
| `Ctrl+Shift+Tab` | Previous tab       |
| `Ctrl+Shift+N`   | New window         |
| `Ctrl+Shift+D`   | Split right        |
| `Ctrl+Shift+E`   | Split down         |
| `Ctrl+=`         | Increase font size |
| `Ctrl+-`         | Decrease font size |
| `Ctrl+0`         | Reset font size    |
