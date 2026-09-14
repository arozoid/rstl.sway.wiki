# install the ISO directly onto the system

the [GitHub Actions build](https://github.com/arozoid/rstl.sway/actions/workflows/build-iso.yml) produces hybrid bootable ISOs for each kernel × flavor × config × arch. they're the quickest way to try rstl.sway without touching your existing install.

the latest 2 releases are kept on the [releases page](https://github.com/arozoid/rstl.sway/releases); artifacts are also uploaded per run.

## iso naming

```
rstlsway-<kernel>-<flavor>-<config>-<arch>-<YYYYMMDD>-x86_64.iso
```

| field | options | notes |
|---|---|---|
| kernel | cachyos / vdpup / rstl | cachyos (linux-cachyos), vdpup (firstrib huge 6.1.52), rstl (rstl.linuz 7.x) |
| flavor | install / install-min / install-base | install = full desktop, install-min = minimal + file manager, install-base = bare minimum |
| config | vim / vim-eolie / mouse / mouse-eolie (install & install-min), standard / eolie (install-base) | vim = nvim + superfile, mouse = micro + rovr, eolie bundles the eolie browser |
| arch | v1 / v2 / v3 | x86-64 microarch; pick the highest your CPU supports (v1 = safe fallback) |

## write to a USB (live session)

```bash
sudo dd if=rstlsway-*.iso of=/dev/sdX bs=4M status=progress
```

or use [Ventoy](https://www.ventoy.net), `cp`, or `rufus`. anything that writes the hybrid ISO. boot from the USB and you're in a fully working rstl.sway desktop. nothing is written to disk.

logins: `root` / `rustle`. the password is `rstl` by default.

## install onto a system disk (frugal install)

the ISO contains a "frugal" directory tree (`<name>/` with vmlinuz, initrd.gz, `00modules.sfs`, `01firmware.sfs`, `07rootfs.sfs`) that can be extracted onto an existing disk partition and booted alongside your other systems via GRUB.

1. mount the ISO:

   ```bash
   sudo mkdir -p /mnt/iso
   sudo mount -o loop,ro rstlsway-*.iso /mnt/iso
   ```

2. pick a partition and copy the frugal (e.g. `/dev/sda3` mounted at `/mnt/disk`):

   ```bash
   sudo mkdir -p /mnt/disk/FRUGALS
   sudo cp -a /mnt/iso/rstlsway /mnt/disk/FRUGALS/rstlsway
   ```

3. find the partition UUID and install GRUB:

   ```bash
   sudo blkid /dev/sda3      # note the UUID
   sudo grub-install          # if GRUB isn't already on the disk
   ```

4. add a GRUB entry. edit `/etc/grub.d/40_custom` and paste this (replace the UUID):

   ```
   menuentry "rstl.sway (frugal)" {
       search --no-floppy --fs-uuid --set=root YOUR-UUID-HERE
       linux   /FRUGALS/rstlsway/vmlinuz w_bootfrom=UUID=YOUR-UUID-HERE=/FRUGALS/rstlsway w_changes=RAM2 logo.nologo
       initrd  /FRUGALS/rstlsway/initrd.gz
   }
   ```

5. rebuild GRUB and reboot:

   ```bash
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```

changes are still RAM-only (`w_changes=RAM2`); the frugal stays read-only on disk. it's multi-boot friendly. each wrap (cachyos / vdpup / rstl) gets its own name under `FRUGALS/`.

## guided disk install (rstl-inst flavor)

the standard CI matrix doesn't build the `rstl-inst` flavor, but you can build it locally:

```bash
git clone --recurse-submodules https://github.com/arozoid/rstl.sway.git/ ~/rstl.sway/
cd ~/rstl.sway/
sudo ./mkfrugal-rstl.sh /tmp/rstl --arch auto --flavor rstl-inst --yes
sudo ./mkfrugal-iso.sh -d /tmp/rstl -n rstlsway -l RSTLSW -o /tmp/rstl-inst.iso
```

write that ISO to USB, boot it, and the `rstl-inst` TUI launches on tty1 with options to install to disk, try live sway, drop to a network shell, or reboot. that's the fully guided path.

## notes

- the whole session runs in RAM. there is no persistent storage by default. save your work to an external drive if you want to keep it.
- the 07rootfs.sfs layer is shared between the three kernel wraps for a given flavor/config/arch, so the ISOs are larger than you'd expect from the kernel sizes alone (the rootfs dominates).
- passwords: change them immediately after boot with `echo 'user:newpass' | sudo chpasswd`.
