via https://groups.google.com/forum/#!topic/nix-devel/CSuqSslbRr8

`cd-image.nix`:

```nix
{ pkgs, lib, config, ... }: {
  imports = [

<nixpkgs/nixos/modules/installer/cd-dvd/installation-cd-graphical-kde.nix>
    /etc/nixos/programmer-dvorak.nix
  ];
}

```
and build it using
```bash
$ nix-build -A system.build.topLevel.isoImage -I
nixos-config=$PWD/cd-image.nix '<nixpkgs/nixos>'
```
