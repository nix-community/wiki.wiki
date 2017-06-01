## Working with the nix store
### Get the store path for a package

```bash
$ nix-repl
nix-repl> :l <nixpkgs>
Added 7486 variables.
nix-repl> "${xorg.libXtst}"                                                                                                 
"/nix/store/nlpnx21yjdjx2ii7ln4kcmbm0x1vy7w9-libXtst-1.2.3"

$ nix-build '<nixpkgs>' --no-build-output -A xorg.libXtst
/nix/store/nlpnx21yjdjx2ii7ln4kcmbm0x1vy7w9-libXtst-1.2.3
```

## Customizing Packages
### Building statically linked packages

```bash
nix-build -E 'with (import ./. {}); (curl.override { stdenv = makeStaticLibraries stdenv;}).out'
```

## Debug a package build

To debug long running builds it can be annoying to start over from scratch again and again.
It is also possible to build packages in a interactive shell instead using `nix-shell`. In a nix-shell
all the [build phases](https://nixos.org/releases/nixpkgs/nixpkgs-0.12/manual/#ssec-stdenv-phases)
of a package build (from `stdenv.mkDeriviation`) are available as shell functions.
In the following an example session is show to fix the failing test suite of the rust compiler:

```bash
$ nix-shell -A rustc
$ unpackPhase
$ cd $sourceRoot
$ type patchPhase # inspect the series of commands of a particular phase
patchPhase is a function
patchPhase ()
{
    runHook prePatch;
    for i in $patches;
    do
        header "applying patch $i" 3;
        local uncompress=cat;
        case "$i" in
            *.gz)
                uncompress="gzip -d"
            ;;
            *.bz2)
                uncompress="bzip2 -d"
            ;;
            *.xz)
                uncompress="xz -d"
            ;;
            *.lzma)
                uncompress="lzma -d"
            ;;
        esac;
        $uncompress < "$i" 2>&1 | patch ${patchFlags:--p1};
        stopNest;
    done;
    runHook postPatch
}
$ patchPhase
$ configurePhase
$ buildPhase
$ checkPhase
# edit...
$ checkPhase
# edit...
```

### See also
[Garbage-collection](https://github.com/nixos-users/wiki/wiki/Garbage-collection)