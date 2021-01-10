# Details

- OS: Arch Linux
- WM: [i3-gaps](https://github.com/Airblader/i3)
- Shell: [zsh](https://wiki.archlinux.org/index.php/zsh) w/ [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh) config framework
- Theme: [Flat-Remix-GTK-Dark](https://drasite.com/flat-remix-gtk)
- Icons: [Tela-black-dark](https://github.com/vinceliuice/Tela-icon-theme)
- Terminal: [Alacritty](https://github.com/alacritty/alacritty)
- Terminal Font: [Hack (Nerd Fonts)](https://aur.archlinux.org/packages/nerd-fonts-hack/)
- Terminal/Polybar color theme: Automatically set using [pywal](https://github.com/dylanaraps/pywal). Theme changes automatically with wallpaper when using my wallpaper scripts (which should always be used).
- Bar: [Polybar](https://github.com/polybar/polybar) (custom theme).
- Compositor: [picom-ibhagwan](https://github.com/ibhagwan/picom)
- File Manager: [Nautilus](https://github.com/GNOME/nautilus) AND [ranger](https://github.com/ranger/ranger)
- Editor: [Neovim](https://neovim.io/)
- App Launcher: [Rofi](https://github.com/davatorium/rofi) (edited theme using [onedark](https://github.com/davatorium/rofi-themes/blob/master/User%20Themes/onedark.rasi) as a base).

## Additional Software

- Lockscreen: [betterlockscreen](https://github.com/pavanjadhaw/betterlockscreen)
- [deadd-notification-center](https://github.com/phuhl/linux_notification_center)

# Installing

Just run `git clone https://github.com/mrniceguy127/dotfiles.git ~/.dotfiles && ~/.dotfiles/dotfile-utils/fullinst`

Any previous dotfiles that will be overwritten will be backed up into `~/.dotfiles/restbak/`, so make sure to move that directory since running this command again will **overwrite** that backup.

## Important Notes:

- The `fullinst` script assumes you are an on an Arch-based distro with `yay` installed. It also assumes this repo is stored at `~/.dotfiles`.
- The theme and icon theme are **_NOT_** included in the package lists.
- .vimrc does not assume any plugins or plugin managers are installed. Edit/create ~/.scripts/env/env.vimplugs to configure plugins.