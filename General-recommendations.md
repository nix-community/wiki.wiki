## Packaging

### Package simple custom scripts

When you have a single Python file as your script, you don't need `src` in your `mkDerivation` and you also don't need to unpack any source code.

The default `mkDerivation` will try to unpack your source code; to prevent that, simply set `unpackPhase = "true";` (this is `/bin/true`, the program that does nothing).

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
  unpackPhase = "true";
  installPhase = ''
    mkdir -p $out/bin
    cp ${./myscript.py} $out/bin/myscript
  '';
};
```
`nix` will automatically replace your `#!/usr/bin/env python3` line with one which invokes the right specific python interpreter (the one for `python36` in the example above), and which does so in an environment that has the Python packages you've specifified in `buildInputs` available.

If you use NixOS, you can then also put your package into `environment.systemPackages`, and `myscript` will be available in shells on that NixOS.

Source: [nh2 @ StackOverflow]( http://stackoverflow.com/questions/43837691/how-to-package-a-single-python-script-with-nix/43837692#43837692 )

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
