**UPDATE: We have migrated the wiki content to mediawiki! New address: https://nixos.wiki/**
[BitlBee](https://en.wikipedia.org/wiki/BitlBee) is a gateway (daemon / client) for IRC.

## Basic configuration

Configure bitlbee as a service running, with plugins enabled. All options `nixos-option services.bitlbee`.

```nix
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