# install with install-min

`install-min.sh` gives you a minimal sway desktop that includes everything install-base has plus audio/video codecs, NetworkManager, bluetooth, swaylock/swayidle, and the extra TUIs (rstl-pick, bluetui, clipse, wiremix, latuicon). the only thing missing is the full program bundle. latuicon is omitted, and only the file manager from your chosen program config is kept.

## prerequisites

- arch linux (or an arch-based distro with pacman)
- a non-root user with sudo privileges

## usage

```bash
git clone https://github.com/arozoid/rstl.sway.git/ ~/.config/rstl.sway/
cd ~/.config/rstl.sway/
./install-min.sh
```

or to run every step without asking:

```bash
./install-min.sh --yes
```

## program configuration

the `RSTL_PROGRAM` variable selects which file manager to install (defaults to `vim`):

| value | editor | file manager |
|---|---|---|
| `vim` (default) | nvim | superfile (`spf`) |
| `mouse` | micro (with cachyos-micro-settings) | rovr |

set it before running the script:

```bash
RSTL_PROGRAM=mouse ./install-min.sh --yes
```

## options

- `RSTL_EOLIE=1` bundles the eolie browser on top:

  ```bash
  RSTL_EOLIE=1 ./install-min.sh --yes
  ```

## what it does

1. ensure sudo privileges
2. copy dotfiles to `~/.config/rstl.sway`
3. install required packages (adds rstl.repo automatically)
4. symlink dotfile directories to their proper paths
5. set up greetd + tuigreet as the login manager
6. set up the wallpaper
7. set up battery alerts (40% / 80%)

## differences from install-base / install

install-min adds everything install-base omits (codecs, bluetooth, NetworkManager, swaylock/swayidle, the TUIs) but keeps the program config minimal. only the file manager is installed, not the full editor bundle + extras. `latuicon` (the icon picker) is only installed by the full `install.sh`.

for the full desktop with all programs and extras, use `install.sh` instead.
