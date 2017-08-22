**UPDATE: We have migrated the wiki content to mediawiki! New address: https://nixos.wiki/**
## nixpkgs replacements
This is a list of [Nixpkgs](https://github.com/nixos/nixpkgs) alternatives.

- [triton](https://github.com/triton/triton) - [differences between nixpkgs and triton](https://triton.github.io/triton/triton-vs-nixos.html)
- [nixcrpkgs](https://github.com/DavidEGrayson/nixcrpkgs) Focus on cross-compiling

## Overlays
Since nixos-17.03 nixpkgs provides the `overlay` feature which can be used to extend the nixpkgs package set ([Chapter about overlays in the nixpkgs manual]( http://nixos.org/nixpkgs/manual/#sec-overlays-install)).

This is an non-exhaustive list of overlays:

- [Rust-nightly overlay]( https://github.com/mozilla/nixpkgs-mozilla ) - [details in nixpkgs manual]( http://nixos.org/nixpkgs/manual/#using-the-rust-nightlies-overlay )

## NixOS enhancements
- [nixsap](https://github.com/zalora/nixsap) - allows to run multiple instances of a service without containers
- [musnix](https://github.com/musnix/musnix) - Real-time audio in NixOS 