**UPDATE: We have migrated the wiki content to mediawiki! New address: https://nixos.wiki/**
## Working with the nix store
### Get the store path for a package

```console
$ nix-repl
nix-repl> :l <nixpkgs>
Added 7486 variables.
nix-repl> "${xorg.libXtst}"                                                                                                 
"/nix/store/nlpnx21yjdjx2ii7ln4kcmbm0x1vy7w9-libXtst-1.2.3"

$ nix-build '<nixpkgs>' --no-build-output -A xorg.libXtst
/nix/store/nlpnx21yjdjx2ii7ln4kcmbm0x1vy7w9-libXtst-1.2.3
```

### Adding files to the store

It is sometimes necessary to add files to the store manually.
This is particularly the case with packages that cannot be downloaded automatically,
for example, proprietary software packages.
For most files, it is sufficient to run:

```console
$ nix-store --add-fixed sha256 /path/to/file
```

Unfortunately, `nix-store` will try to load the entire file into memory,
which will fail if the file size exceeds available memory.
If we have root access, we can copy the file to the store ourselves:

```console
$ sudo unshare -m bash  # open a shell as root in a private mount namespace
$ largefile=/path/to/file
$ hash=$(nix-hash --type sha256 --flat --base32 $largefile)  # sha256 hash of the file
$ storepath=$(nix-store --print-fixed-path sha256 $hash $(basename $largefile))  # destination path in the store
$ mount -o remount,rw /nix/store  # remount the store in read/write mode (only for this session)
$ cp $largefile $storepath  # copy the file
$ printf "$storepath\n\n0\n" | nix-store --register-validity --reregister  # register the file in the Nix database
$ exit  # exit to the original shell where /nix/store is still mounted read-only
```

## Build nixos from nixpkgs repo

The following snippet will build the system from a git checkout:

```console
$ nixos-rebuild -I nixpkgs=/path/to/nixpkgs switch
```

This method can be used when testing nixos services for a pull request to nixpkgs.

Building nixos from a git is an alternative to using nix channels and set up permanent following this [blog article](http://anderspapitto.com/posts/2015-11-01-nixos-with-local-nixpkgs-checkout.html). 
It has a couple of advantages over nixpkgs as it allows back-porting of packages/changes to stable versions
as well as applying customization.

Use the following command to build directly from a particular branch of a repo in github:

```console
$ nixos-rebuild -I nixpkgs=https://github.com/nixcloud/nixpkgs/archive/release-17.03.tar.gz switch
```

## Building a service as a VM (for testing)

While `nixos-rebuild build-vm` allows to build a vm out of the current system configuration, there is a more light-weight alternative when only a single service needs to be tested.

Given the following configuration:

```nix
# vm.nix
{ lib, config, ... }:                                                                                                  
{                                                                                                                                      
  services.tor.enable = true;                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               
  users.users.root.initialPassword = "root";                                                                                           
}
```

a vm can be build using the following command:

```console
$ nixos-rebuild -I nixpkgs=/path/to/nixpkgs -I nixos-config=./vm.nix build-vm
```

where `-I nixpkgs=/path/to/nixpkgs` is optionally depending whether the vm should be build from git checkout or a channel.

On non-nixos (linux) systems the following command can be used instead:

```console
nix-build '<nixpkgs/nixos>' -A vm -k -I nixos-config=./vm.nix
```

## Reuse a package as a build environment
As packages already contains all build dependencies, they can be reused to a build environment quickly.
In the following a setup for the cmake-based project [bcc](https://github.com/iovisor/bcc) is shown.
After obtaining the source:

```console
$ git clone https://github.com/iovisor/bcc.git
$ cd bcc
```

Add the following `default.nix` to the project:

```nix
with import <nixpkgs> {};
linuxPackages.bcc.overrideDerivation (old: {
  # overrideDerivation allows it to specify additional dependencies
  buildInputs = [ bashInteractive ninja ] ++ old.buildInputs;
})
```

To initiate the build environment run `nix-shell` in the project root directory

```console
# this will download add development dependencies and set up the environment so build tools will find them.
$ nix-shell
```

The following is specific to bcc or cmake in general:
(so you need to adapt the workflow depending on the project, you hack on)

```console
$ mkdir build
$ cd build
# cmakeFlags is also defined in the bcc package. autotools based projects might defined $configureFlags
$ eval cmake $cmakeFlags ..
$ make
```

## Customizing Packages

### Upgrading individual packages to a different channel

One can track multiple channels on NixOS simultaneously, and then declaratively change packages from the default channel to another one. 

For example one can have both the unstable and stable channels on system root:

    $ sudo nix-channel --list
    nixos https://nixos.org/channels/nixos-17.03
    nixos-unstable https://nixos.org/channels/nixos-unstable

and the following in `configuration.nix`:

    nixpkgs.config = 
    {
        # Allow proprietary packages
        allowUnfree = true;

        # Create an alias for the unstable channel
        packageOverrides = pkgs: 
        {
            unstable = import <nixos-unstable> 
                { 
                    # pass the nixpkgs config to the unstable alias
                    # to ensure `allowUnfree = true;` is propagated:
                    config = config.nixpkgs.config; 
                };
        };
    };

which allows you to switch particular packages to the unstable channel:

    environment = 
    {
        systemPackages = 
            with pkgs; 
            [
                ddate
                devilspie2
                evince
                unstable.google-chrome
                ...
                zsh
	    ]; 
    };

### Building statically linked packages

```bash
$ nix-build -E 'with (import ./. {}); (curl.override { stdenv = makeStaticLibraries stdenv;}).out'
```

### Rebuild a package with debug symbols

```bash
$ nix-build -E 'with import <nixpkgs> {}; enableDebugging st'
$ file result/bin/st
result/bin/st: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /nix/store/f111ij1fc83965m48bf2zqgiaq88fqv5-glibc-2.25/lib/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, not stripped, with debug_info
```

## Debug a package build

To debug long running builds it can be annoying to start over from scratch again and again.
It is also possible to build packages in a interactive shell instead using `nix-shell`. In a nix-shell
all the [build phases](https://nixos.org/releases/nixpkgs/nixpkgs-0.12/manual/#ssec-stdenv-phases)
of a package build (from `stdenv.mkDeriviation`) are available as shell functions.
In the following an example session is shown how to fix the failing test suite of the rust compiler:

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

## Using nixxp

### See also
[Nix store on NFS](https://github.com/nixos-users/wiki/wiki/NFS#nix-store-on-nfs)

[Garbage-collection](https://github.com/nixos-users/wiki/wiki/Garbage-collection)