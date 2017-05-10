People do cool stuff with nix, this is an non-exhaustive overview sorted by name, not relevance.

* [nix-bundle](https://github.com/matthewbauer/nix-bundle) - package Nix attributes into single-file executables.
* [nix-darwin](https://github.com/LnL7/nix-darwin) - NixOS modules for Darwin
* [nix-index](https://github.com/bennofs/nix-index) - Quickly locate nix packages with specific files
* [nix-user-chroot]( https://github.com/lethalman/nix-user-chroot ) - install nix as an unpriviliged user on any system
* [nox](https://github.com/madjar/nox)
* [not-os](https://github.com/cleverca22/not-os) - build a system firmware for embedded devices
* [styx](https://github.com/styx-static/styx) - Static site generator in Nix expression language

# Language specific Package helper
The official overview can be found in the [nixpkgs manual]( http://nixos.org/nixpkgs/manual/#chap-language-support )

* Go:
  - [go2nix](https://github.com/kamilchm/go2nix)
* Python:
  - [pip2nix](https://github.com/johbo/pip2nix)
  - [pypi2nix](https://github.com/garbas/pypi2nix)
  - [python2nix)(https://github.com/proger/python2nix)
  - [nix-pip](https://github.com/badi/nix-pip)
* Node.js
  - [node2nix](https://github.com/svanderburg/node2nix)
  - [npm2nix](https://github.com/NixOS/npm2nix)

  - yarn-based (carry the same name but different implementations):
    - [yarn2nix](https://github.com/moretea/yarn2nix) by moretea
    - [yarn2nix](https://github.com/Profpatsch/yarn2nix) by Profpatsch
* Ruby:
  - [bundix](https://github.com/manveru/bundix)
* Haskell
  - [cabal2nix](https://github.com/NixOS/cabal2nix)
* Scala
  - [sbtix](https://github.com/teozkr/Sbtix)
* Elisp
  - [emacs2nix](https://github.com/ttuegel/emacs2nix)
* Rust
  - [cratesio2nix](https://github.com/williamyaoh/cratesio2nix)
  - [nixcrates](https://github.com/fractalide/nixcrates)

# Extensions/Overlays/Sample Configuration for nixpkgs

* [nixos-hardware]( https://github.com/NixOS/nixos-hardware/ ) - NixOS code snippets for dedicated hardware
* [nixpkgs-mozilla](https://github.com/mozilla/nixpkgs-mozilla) - Overlay for firefox-dev and gecko packages