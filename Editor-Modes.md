**UPDATE: We have migrated the wiki content to mediawiki! New address: https://nixos.wiki/**
This is a list of editor modes for Nix syntax.

- Emacs
  - [nix-mode official](https://github.com/NixOS/nix/blob/master/misc/emacs/nix-mode.el) available in [melpa](https://melpa.org/)
  - [@matthewbauer's nix-mode](https://github.com/matthewbauer/nix-mode)
  - [@marsam's nix-mode](https://github.com/emacs-pe/nix-mode)
  - [nix-buffer](https://github.com/shlevy/nix-buffer)
- Vim
  - [vim-nix](https://github.com/LnL7/vim-nix)

Usage:
```nix
{ # /etc/nixos/configuration.nix
  environment.systemPackages = [
    (pkgs.vim_configurable.customize {                                                                                                                                                                                                     
      name = "vim";                                                                                                                                                                                                                                                                                                                                 
      vimrcConfig.packages.myplugins = with pkgs.vimPlugins; {                                                                                                                                                                                                                                                                                                                                                                                                     
        start = [ vim-nix ]; # load plugin on startup                                                                                                                                                                                                                                      
      };                                                                                                                                                                                                                                        
    })
  ];
}
```

- IntelliJ IDEA
  - [nix-idea](https://github.com/NixOS/nix-idea)
- Eclipse
  - [nix-eclipse](https://github.com/NixOS/nix-eclipse)
- Sublime Text
  - [sublime-nix](https://github.com/wmertens/sublime-nix)
- Atom
  - [atom-nix](https://github.com/wmertens/atom-nix)
- Visual Studio Code
  - [vscode-nix](https://github.com/bbenoist/vscode-nix)
- Howl
  - [howl-nix](https://github.com/rokf/howl-nix)
