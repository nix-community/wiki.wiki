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