## Both 32bit and 64bit Support
The default wine package only supports 32bit apps, 
to make it work with 64bit as well you have to override the wineBuild option

like this

```
environment.systemPackages = with pkgs; [
    ...
    (wine.override { wineBuild = "wineWow"; })
    ...
]
```

when running `nixos-rebuild switch` the wine package will be rebuilt from source and might take a while to compile (about 9 minutes on an i7)

You can do this with wineStaging as well

```
environment.systemPackages = with pkgs; [
    ...
    (wineStaging.override { wineBuild = "wineWow"; })
    ...
]
```

The `override` method is mentioned in [the manual](https://nixos.org/nixos/manual/index.html#sec-customising-packages)

### 64Bit Only Support

To get a 64bit only wine you can override the same variable in your system packages list but with "wine64" instead

```
environment.systemPackages = with pkgs; [
    ...
    (wine.override { wineBuild = "wine64"; })
    ...
]
```

And of course this can also be done with wineStaging

```
environment.systemPackages = with pkgs; [
    ...
    (wineStaging.override { wineBuild = "wine64"; })
    ...
]
```
