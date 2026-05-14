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
- Type "haku", "hakunet" in terminal to open Haku Space at workspace 1, use clear argument to clear them (e.g: "haku clear")
- In Haku Space (which open by SUPER + TAB). You can change rofi "app to open" by Setting at the end of list
- Cava under waybar will automatically close when focus fullscreen (maximize)

> If you have a question, please express your issue in Discussions

---
Hope these are useful for you :)



