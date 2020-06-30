# Screenshots (details below)

![Preview 1](https://raw.githubusercontent.com/mrniceguy127/dotfiles/master/screenshots/koishi-theme-prev0000.png)
![Preview 2](https://raw.githubusercontent.com/mrniceguy127/dotfiles/master/screenshots/koishi-theme-prev0002.png)
![Preview 3](https://raw.githubusercontent.com/mrniceguy127/dotfiles/master/screenshots/koishi-theme-prev0001.png)

# Details

- OS: Arch Linux
- WM: [i3-gaps](https://github.com/Airblader/i3)
- Shell: [zsh](https://wiki.archlinux.org/index.php/zsh)
- Theme: [Flat-Remix-GTK-Dark](https://drasite.com/flat-remix-gtk)
- Icons: [Tela-black-dark](https://github.com/vinceliuice/Tela-icon-theme)
- Terminal: [urxvt](https://wiki.archlinux.org/index.php/Rxvt-unicode)
- Terminal Font: [Hack (Nerd Fonts)](https://aur.archlinux.org/packages/nerd-fonts-hack/)
- Bar: [Polybar](https://github.com/polybar/polybar) (custom theme).
- Compositor: [tryone144's compton fork](https://github.com/tryone144/compton)
- File Manager: [Nautilus](https://github.com/GNOME/nautilus) AND [ranger](https://github.com/ranger/ranger)
- Editor: [Neovim](https://neovim.io/)
- Vim Theme: [Odyssey](https://github.com/ludokng/vim-odyssey)
- App Launcher: [Rofi](https://github.com/davatorium/rofi) (edited theme using [onedark](https://github.com/davatorium/rofi-themes/blob/master/User%20Themes/onedark.rasi) as a base).

## Additional Software

- Lockscreen: [betterlockscreen](https://github.com/pavanjadhaw/betterlockscreen)
- [deadd-notification-center](https://github.com/phuhl/linux_notification_center)

# Installing

On Arch, you can install these packages AND dotfiles very quickly. Assuming this repository was stored at `~/.dotfiles` (the README being at `~/.dotfiles/README.md`), simply run:

```
sudo pacman -S $(cat ~/.dotfiles/pkgs/com-pkg-list)
yay -S $(cat ~/.dotfiles/pkgs/aur-pkg-list)
~/.dotfiles/dotfile-utils/restdots
~/.dotfiles/dotfile-utils/extsetup
```

Obviously the second line depends on your AUR helper if you use one. Your previous dotfiles will be backed up into `~/.dotfiles/restbak/`, so make sure to move that directory since running this command again will **overwrite** that backup.

Important Notes:

- The theme, icon theme, and vim theme are **_NOT_** included in the package lists.
- Vim is installed instead of Neovim. If you want to use Neovim, just set it up with the same .vimrc.
- .vimrc does not assume any plugins or plugin managers are installed. Edit/create ~/.scripts/env/env.vimplugs to configure plugins.