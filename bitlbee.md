## Basics
Configure bitlbee as a service running, with plugins enabled. All options `nixos-option services.bitlbee`.
```
services.bitlbee = {
  enable = true;
  plugins = [
    pkgs.bitlbee-facebook
    # all plugins: `nix-env -qaP | grep bitlbee-`
  ];
}
```
## Enable libpurple plugins for bitlbee
**PLEASE SHARE YOUR KNOWLEDGE HERE**
