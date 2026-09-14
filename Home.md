# rstl.sway ⋅ 370 MiB desktop

ultra lean & minimalistic sway config (based on arch linux) for those who want to make the most of their screen space while keeping all the features and storage space (optimized for laptops)

pick how you wanna install:

- [install the ISO directly onto the system](Frugal-ISO) (live USB / frugal to disk)
- [install with install-base](Install-with-install-base) (bare minimum sway desktop)
- [install with install-min](Install-with-install-min) (minimal with file manager)
- [install manually](Manual-Install) (do everything yourself)

or if you just want the full desktop with sane defaults on a fresh arch install:

```bash
git clone https://github.com/arozoid/rstl.sway.git/ ~/.config/rstl.sway/
cd ~/.config/rstl.sway/
./install.sh
```

follow the steps and that's basically it.

---

the **default password is** `rstl`. change it right after first boot:

```bash
echo 'user:your-new-password' | sudo chpasswd
```

the ISOs run entirely in RAM (`w_changes=RAM2`), so nothing is written to disk unless you explicitly install onto a partition.

## credits

[melatonia/meloworld-dotfiles](https://github.com/melatonia/meloworld-dotfiles) for the chime startup desktop sound and the default wallpaper :3

[firstrib/firstrib](https://gitlab.com/firstrib/firstrib) for the "firstrib" initrd and for some initrd and frugal install scripts (which i had remastered for this repo)

[CachyOS](https://cachyos.org) for the CachyOS kernel and the linux-cachyos-bore base for [rstl.linuz](https://github.com/arozoid/rstl.linuz)!
