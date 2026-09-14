# install with install-base

`install-base.sh` gives you the bare minimum sway desktop on any arch linux system. it has no audio/video codecs, no bluetooth, no NetworkManager (it uses `wpa_cli`/`wpa_supplicant` instead), no swaylock/swayidle, and no TUIs (rstl-pick, bluetui, clipse, wiremix, latuicon). it keeps the sway + tuigreet + yambar + rofi + foot base.

this is what the CI builds use as the starting point for the ISOs.

## prerequisites

- arch linux (or an arch-based distro with pacman)
- a non-root user with sudo privileges

## usage

```bash
git clone https://github.com/arozoid/rstl.sway.git/ ~/.config/rstl.sway/
cd ~/.config/rstl.sway/
./install-base.sh
```

or to run every step without asking:

```bash
./install-base.sh --yes
```

## what it does

the script runs these steps, prompting you to confirm or skip each one:

1. ensure sudo privileges
2. copy dotfiles to `~/.config/rstl.sway`
3. install required packages (adds rstl.repo automatically)
4. symlink dotfile directories to their proper paths
5. set up greetd + tuigreet as the login manager
6. set up the wallpaper
7. set up battery alerts (40% / 80%)

no editor / file manager program configuration is applied. install-base is flavor-agnostic.

## options

- `RSTL_EOLIE=1` bundles the eolie browser on top of the base desktop:

  ```bash
  RSTL_EOLIE=1 ./install-base.sh --yes
  ```

## post-install

- enable the login manager: `sudo systemctl enable greetd` (and mask `getty@tty1` so greetd takes over)
- install the first-login hook:

  ```bash
  sudo install -Dm755 ~/.config/rstl.sway/scripts/first-login.sh /usr/local/bin/rstl-first-login
  ```

- drop your wallpaper at `~/Pictures/Wallpapers/wallpaper.jpg` or edit `~/.config/rstl.sway/wallpaper`
- battery alerts run via cronie. add `~/.config/rstl.sway/scripts/batt.sh` to your crontab (see step 6 of `install.sh` for details)
- `rstlpk` (our minimal polkit agent) is fetched from GitHub releases on first run; no manual setup needed

## differences from install-min / install

install-base intentionally omits: swaylock/swayidle, NetworkManager, bluez, all audio/video codecs (flac, mpg123, opus, libvorbis, speex, sbc, dav1d, libvpx, openh264), and all the extra TUIs (rstl-pick, bluetui, clipse, wiremix, latuicon). clipboard history uses `cliphist` instead of `clipse`. the sway config is patched at install time so the missing binaries are never called.
