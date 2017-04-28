For commodity PC hardware the [official manual](https://nixos.org/nixos/manual/index.html#ch-installation) should covers the most use cases.

## Install Nixos on VPS/Cloud-Provider

Not all providers allow to upload own images or provide NixOS images for installation. However there are a few
ways to install NixOS anyhow.

[nixos-in-place](https://github.com/jeaye/nixos-in-place) is a generic approach, to install NixOS from an existing Linux.

A different approach is to build an kexec to start the installer from an booted linux as shown in this [repo](https://github.com/cleverca22/nix-tests/tree/master/kexec)

## Install Stories
Add the code you needed to run in order to deploy NixOS at $provider .
### Hetzner
Hetzner provides an [interface](https://wiki.hetzner.de/index.php/LARA/en#Installing_an_OS) to upload your own ISO-images. However you may want to build your own iso-image, which has openssh with ssh keys due the lack of a remote console. An easier method to install NixOS on Hetzner, is to use the existing integration into [NixOps](https://nixos.org/nixops/manual/#idm140737318364240)
### Digitalocean
On Digitalocean the project [nixos-infect](https://github.com/elitak/nixos-infect) can be used to transform an existing installation into NixOS. This method will be also used in [NixOps](https://nixos.org/nixops/manual/#sec-deploying-to-digital-ocean).
### CloudAtCost
### scaleways
### ...