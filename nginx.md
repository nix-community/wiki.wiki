**UPDATE: We have migrated the wiki content to mediawiki! New address: https://nixos.wiki/**
## Sample setups
Static blog with ssl enforced in `configuration.nix`
```
services.nginx = {
  enable = true;
  virtualHosts."blog.example.com" = {
    enableSSL = true;
    enableACME = true;
    forceSSL = true;
    root = "/var/www/blog";
  };
};
```
