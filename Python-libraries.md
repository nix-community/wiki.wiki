## Organization 

Expressions for Python libraries should be placed in `pkgs/development/python-modules/<name>/default.nix`.

Then they should be referenced from `pkgs/top-level/python-packages.nix` like in this example:

    aenum = callPackage ../development/python-modules/aenum { };

### TODO

Most libraries are defined directly in `pkgs/top-level/python-packages.nix`. This should change! If you have time, take an existing library and move it to its own `python-module`.