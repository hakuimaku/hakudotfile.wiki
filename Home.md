# Welcome to the hakudotfile wiki!


⚠️ **If you are using my dotfiles for your main desktop.**
- Important note for configuration files (waybar, kitty, hyprlock, rofi, swaync): make sure to synchronize your edits with their corresponding **.in** files (e.g., `kitty.conf` == `kitty.conf.in`).

- If you want to avoid any hassle, **edit the .in files instead of the standard ones.** Why? Because when you run `updatetheme`, it pulls the content from the `.conf.in` (or `.css.in`, etc.) files to override the `.conf` (or `.css`, etc.) files. This process is designed to ensure global font changes are applied consistently.

- If you want to know how it works, please read updatetheme script (located at ~/.local/bin)

---

# ✨ Get Started
## 1) Enable ly services for login into hyprland:
``` bash
systemctl enable ly@tty1.service
systemctl disable getty@tty1.service
```

## 2) Downgrade hyprland
- Because this dotfile was made from hyprland 0.54.3, so we need to downgrade version of hyprland manually
- Type in terminal:
``` bash
sudo downgrade hyprland
```
- Select 0.54.3 version and enter, add hyprland into ignorepkg too
- Reboot to apply

## 3) Use Cava
- You should config pipewire to use my cava config
- Or you just change in file config (read cava wiki for more method):
```
[input]
method = pipewire <--- here
```

## 4) Choose Theme, Icon (by GTK Setting)
- Select GTK Settinhg in rofi menu (SUPER + R)
- To choose theme, icon, mouse, font,... for gtk app
- If you want to config style more rounding for nemo. Here I've quick setup for newbie:
```
mkdir -p ~/.config/gtk-3.0
nano ~/.config/gtk-3.0/gtk.css
```
And paste this:
```
.nemo-window .primary-toolbar button {
    border-radius: 8px;
    padding: 4px;
}

.nemo-window .sidebar .cell {
    padding: 6px 1px;
}
```

## 5) Select Global Font
- I've made a feature for change waybar, swaync, rofi, hyprlock and kitty font
- Go to `~/.config/hypr/env.conf` to change it
- Type `updatetheme` in terminal to apply
