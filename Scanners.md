## Add SANE firmware

Many scanners require firmware blobs which can be downloaded from the website of the scanner or extracted from the drivers they provide. Once you have the appropriate firmware you need to tell SANE where to find it in your configuration.nix:

    hardware.sane.enable = true;
    nixpkgs.config.sane.snapscanFirmware = /firmware/esfw41.bin;
    nixpkgs.config.packageOverrides = pkgs: {
      xsaneGimp = pkgs.xsane.override { gimpSupport = true; };
    };

## Support for HP scanners

`hardware.sane.extraBackends = [ pkgs.hplipWithPlugin ];`

## Non-root scanning

It seems like you might need to add group scanner to users which should be allowed to use scanner. 