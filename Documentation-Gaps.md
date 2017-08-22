**UPDATE: We have migrated the wiki content to mediawiki! New address: https://nixos.wiki/**
# Documentation Gaps

It's possible this is just me, but I find that there's several concepts implied by the Nix manuals that aren't explained well there. I'd like to contribute documentation for those myself, but there are cases where I don't understand it myself. (Or else I wouldn't want there to be documentation.)

There's no small danger that as I learn the answers to my questions, I'll forget the question in the first place, so I'd like to keep a little list of them here, by way of note taking.

I've noticed that several members of the community seem to know answers to these questions off the top of their heads - I hope they don't take the existence of this page personally: I'd love to bug them less on IRC.

## What are setup hooks?

http://nixos.org/nixpkgs/manual/#ssec-setup-hooks enumerates projects that provide them. I think they're scripts that get run in dependent derivations during `$stdenv/setup`

> **Answer:**
> 
> Mostly yes. Some of them [are automatically enabled by default](https://github.com/NixOS/nixpkgs/blob/c3b2c5bf77f9d437b4656f0244bcdf2ab8d0102c/pkgs/stdenv/generic/default.nix#L101-L111). Others you can enable on-demand, by adding them to your `buildInputs` &mdash; e.g. `buildInputs = [ makeWrapper ];` (to find the "proper" name for this use, you must go [top-level hunting](https://search.nix.gsc.io/?q=makeWrapper%20%3D&i=nope&files=&repos=)). Then they will either auto-inject some steps into build phases (e.g. [`pkgconfig`](https://github.com/NixOS/nixpkgs/blob/0e9e77750818f40303c72ad658b3dca299591e4f/pkgs/development/tools/misc/pkgconfig/default.nix#L8) or autoconf), or allow you to use some useful scripts during build easily (e.g. `makeWrapper` &mdash; see [wrapProgram](https://github.com/NixOS/nixpkgs/blob/0e9e77750818f40303c72ad658b3dca299591e4f/pkgs/build-support/setup-hooks/make-wrapper.sh#L130) and [makeWrapper](https://github.com/NixOS/nixpkgs/blob/0e9e77750818f40303c72ad658b3dca299591e4f/pkgs/build-support/setup-hooks/make-wrapper.sh#L1) docs for details, then [grep in nixpkgs](https://search.nix.gsc.io/?q=wrapProgram&i=nope&files=&repos=) for numerous usage examples).
>
> See also [<nixpkgs>/pkgs/build-support/setup-hooks](https://github.com/NixOS/nixpkgs/tree/master/pkgs/build-support/setup-hooks) for a list of some common setup hooks.

## What's the relationship between `nix-env` and `buildEnv`

AFAICT, `nix-env` somehow assembles a `buildEnv` expression and the realization of that expression becomes a profile, somehow.

1. [**nix**/user-env/]( https://github.com/NixOS/nix/blob/215b70f51e5abd350c9b7db656aedac9d96d0046/src/nix-env/user-env.cc#L108 )
2. [**nix**/corepkgs/buildenv.nix](https://github.com/NixOS/nix/blob/master/corepkgs/buildenv.nix)
3. [**nix**/src/buildenv/](https://github.com/NixOS/nix/tree/master/src/buildenv)

**#1** loads the nix file in **#2** and uses it to merge everything together, and **#2** uses a copy of **#3** that was compiled when nix got built

## How to add a new cross-compilation target/platform?

Creating a new `crossSystem` requires many parameters, which are severely undocumented. The official manual only glances over how to use cross compilation for pre-existing platforms, but not how to define new platforms.

## Does nix support binary grafting like guix?

Grafting in guix is the concept ofr replacing a dependency in a package without needing to rebuild every package using it as build input. This functionality can be used to significantly lower the time of rebuilding packages with security updates.

In nixpkgs there is [replace-dependency](https://github.com/NixOS/nixpkgs/blob/master/pkgs/build-support/replace-dependency.nix ) which provides this functionality but it is neither used nor explicitly documented as of right now (2017-06-22).

> **Answer:**
> There is an open [pull request](https://github.com/NixOS/nixpkgs/pull/10851/) and [blog article](https://theshortlog.com/2016/10/01/Nix-security-updates-update/) to implement security updates