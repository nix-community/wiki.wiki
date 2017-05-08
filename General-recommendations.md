## Packaging

### Package simple custom scripts

For scripts like a single Python file, it is not necessary to specify `src` in `mkDerivation`.
The default `mkDerivation` will attempt to unpack your source code. This can be prevented that by applying `unpackPhase = ":";` (`:` is a no-op in shell scripts).

```nix
myscript-package = pkgs.stdenv.mkDerivation {
  name = "myscript";
  buildInputs = [
    (pkgs.python36.withPackages (pythonPackages: with pythonPackages; [
      consul
      six
      requests2
    ]))
  ];
  unpackPhase = ":";
  installPhase = "install -m755 -D ${./myscript.py} $out/bin/myscript";
};
```
`nix` will automatically replace shebangs, for ex. `#!/usr/bin/env python3` with dependencies given in `buildInputs`.
As the derivation got `pkgs.python36.withPackages (...)` in `buildInputs`, it will create a [virtualenv](https://virtualenv.pypa.io/en/stable/)-like python wrapper.
The python wrapper will have all specified dependencies and will be used to call the script.

In NixOS, the package can be put into `environment.systemPackages`, and `myscript` will be available as a global command.

Source: [nh2 @ StackOverflow]( http://stackoverflow.com/questions/43837691/how-to-package-a-single-python-script-with-nix/43837692#43837692 )

A more lightweight alternative is to use `nix-shell` in the shebang line as described in this [gist](https://gist.github.com/travisbhartwell/f972aab227306edfcfea)

## Security

### Dnscrypt

Usually dns is not encrypted and unauthenticated by default. 
Some countries or provider may change the result of domain resolution.
The following snippet will enable dnscrypt and set it as the default
system resolver.

```nix
{ # configuration.nix
  services.dnscrypt-proxy = {
    enable = true;
    # the official default resolver is unreliable from time to time
    # either use a different, trust-worthy one from here:
    #   https://github.com/jedisct1/dnscrypt-proxy/blob/master/dnscrypt-resolvers.csv 
    # or setup your own.
    #resolverName = "cs-de";
  };
  networking.extraResolvconfConf = ''
    name_servers='127.0.0.1'
  '';
}
```
