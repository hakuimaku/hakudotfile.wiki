# Haku Space Wiki

### ⚠️ If you are using my dotfiles for your main desktop, please read the following important note:
Important note for configuration files (waybar, kitty, hyprlock, rofi, swaync): make sure to synchronize your edits with their corresponding **.in** files (e.g., `kitty.conf` == `kitty.conf.in`).

If you want to avoid any hassle, **edit the .in files instead of the standard ones.** Why? Because when you run `updatetheme`, it pulls the content from the `.conf.in` (or `.css.in`, etc.) files to override the `.conf` (or `.css`, etc.) files. This process is designed to ensure global font changes are applied consistently.

If you want to know how it works, please read updatetheme script (located at ~/.local/bin)

---

### Hyprland Configuration
- Base configurations are in `hyprland.conf`
- Keybindings are separated in `keybinding.conf` for easy customization

---

### Global font (I will make Global color soon)
- Change global font in `~/.config/hypr/env.conf`
- The font will be applied to Waybar, Kitty, Rofi, Swaync, Hyprlock
- type `updatetheme` in terminal to update font

---

### Item Located
- **Icons:** Located at `~/.icons`
- **Themes:** Located at `~/.themes`
- **User scripts** are stored in `~/.local/bin`
- **Fastfetch logo** files are stored in `~/Documents`
- **Wallpaper** stored in `~/Pictures/Wallpapers`
- **Lively wallpaper** stored in `~/Videos/Wallpapers`
> Create folder Preview `~/Videos/Wallpapers/Preview` and add image .jpg/.png (same name with video) to appear thumbnail in rofi select menu if you want to use lively wallpaper

---

### Waybar
- To enable module Clock, go to waybar config file and change your timezone, locale.gen
- Use scroll mouse to change volume/brightness value
- On Brightness module, left-click to enable hyprsunset and right-click to disable it
- On Volume module, left-click to Mute, right-click to open pavucontrol
- Click on Clock to open Haku Menu

---

### Useful Tips
- SUPER + TAB or press module clock on waybar or type "quick_settings" in kitty to open Haku Menu :p
- Type "haku", "hakunet" in terminal to open Haku Space at workspace 1, use clear argument to clear them (e.g: "haku clear")
- SUPER + Y to change wallpaper
- SUPER SHIFT + Y to change lively wallpaper (Video)
- In Haku Space (which open by SUPER + TAB). You can change rofi "app to open" by Setting at the end of list
- Edit `hyprland.conf` for window rules and general settings
- Modify `keybinding.conf` for keyboard shortcuts
- Cava under waybar will automatically close when focus fullscreen (maximize)

---
Hope these are useful for you :)



