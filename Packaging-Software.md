A good start for packaging your first piece if software is the [Quickstart Chapter in the nixpkgs manual](http://nixos.org/nixpkgs/manual/#chap-quick-start)
## Software built with Autotools
Add `autoreconfHook` to `buildInputs` to automatically build software which uses `automake` and `autoconf`:
```
  buildInputs = [ ...  autoreconfHook ];
```
Examples in nixpkgs:
 * [samplicator]( https://github.com/NixOS/nixpkgs/blob/f4c253ff2f68fbe3e302f944e8347233d9dc8c9d/pkgs/tools/networking/samplicator/default.nix )
## Caveats
After packaging software and successfully generating an executable some functions of the package might still not work. This is a collection of error and how to fix them:

***

`GLib-GIO-Message: Using the 'memory' GSettings backend.  Your settings will not be saved or shared with`

Fixed by adding `wrapGAppsHook` to buildInputs:
```
  buildInputs = [ ...  wrapGAppsHook ];
```
Sample PR in nixpkgs:
* [networkmanagerapplet](https://github.com/NixOS/nixpkgs/pull/24617/files)