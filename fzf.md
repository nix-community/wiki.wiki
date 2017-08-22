**UPDATE: We have migrated the wiki content to mediawiki! New address: https://nixos.wiki/**
[fzf](https://github.com/junegunn/fzf) is a general-purpose command-line fuzzy finder.

# Shell extensions

fzf provides additional key bindings (CTRL-T, CTRL-R, and ALT-C) for shells

First install `fzf` in your profile, then use one of the following methods:

## Bash

To enable fzf in bash add the following line to .bashrc

```bash
if command -v fzf-share >/dev/null; then
  source "$(fzf-share)/key-bindings.bash"
fi
```

## ZSH

To enable fzf in zsh add the following line to .zshrc

```zsh
if [ -n "${commands[fzf-share]}" ]; then
  source "$(fzf-share)/key-bindings.zsh"
fi
```