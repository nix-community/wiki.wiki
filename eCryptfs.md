[eCryptfs](http://ecryptfs.org/) is a cryptographic filesystem encrypting each file individually. Add those to you `environment.systemPackages`:

```nix
{
  environment.systemPackages = [
    ecryptfs
    ecryptfs-helper
  ];
}
```

`ecryptfs-helper` contains utilities to facilitate e.g. encrypting your home folder, mounting it as user, and data recovery.

To encrypt your home folder, read e.g. `man ecryptfs-setup-private`.

To automatically mount your private folder on login with `PAM`, add this to your `config`:

```nix
{
  security.pam.enableEcryptfs = true;
}
```