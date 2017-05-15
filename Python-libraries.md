## Contribution guidelines

According to the [official guidelines](https://nixos.org/nixpkgs/manual/#contributing-guidelines) for python
new package expressions should be placed in `pkgs/development/python-modules/<name>/default.nix`. Those expressions are then referenced from `pkgs/top-level/python-packages.nix` like in this example:

```nix
{
  aenum = callPackage ../development/python-modules/aenum { };
}
```

The reasoning behind this is the large size of `pkgs/top-level/python-packages.nix`.
Unfortunately most libraries are still defined in-place in `pkgs/top-level/python-packages.nix`. If 
a change to library is necessary or an update is made, it is recommend to move the modified package out of `pkgs/top-level/python-packages.nix`.

# External Documentation
* [Python user guide in nixpkgs manual](https://nixos.org/nixpkgs/manual/#python)
* [Python on nix by Frederik Rietdijk](https://media.readthedocs.org/pdf/python-on-nix/latest/python-on-nix.pdf)