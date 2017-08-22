**UPDATE: We have migrated the wiki content to mediawiki! New address: https://nixos.wiki/**
## Bluetooth headsets with Pulseaudio

```nix
{
  hardware.pulseaudio = {
    enable = true;
    package = pkgs.pulseaudioFull;
  };
  hardware.bluetooth.enable = true;
}
```

After updating the configuration

```console
nixos-rebuild switch
```

I had to restart the system for pulseaudio to load the bluetooth module.

`pactl list` should show the bluetooth module.

As I'm not using a desktop-manager I've configured the device from the command line following 
[ArchLinux instructions](https://wiki.archlinux.org/index.php/Bluetooth_Headset)

```console
$ bluetoothctl
[bluetooth] # power on
[bluetooth] # agent on
[bluetooth] # default-agent
[bluetooth] # scan on
...put device in pairing mode and wait [hex-address] to appear here...
[bluetooth] # pair [hex-address]
[bluetooth] # connect [hex-address]
```
I've then played some audio and opened configured PulseAudio using pavucontrol.
I changed the headset profile to "High Fidelity Playback (A2DP Sink)" for decent audio quality.

## How-Tos
* [scripting pulseaudio,bluetooth and jack]( http://anderspapitto.com/posts/2016-11-07-scripting_pulseaudio_bluetooth_jack.html )