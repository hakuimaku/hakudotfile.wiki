# Keybindings (Hyprland) — Haku Space

**Legend**
- `mainMod` = `SUPER`
- `terminal` = `kitty`
- `filemanager` = `nemo`
- `browser` = `zen-browser`
- `menu` = `rofi -show drun`

---

## 1) Scripts (`~/.local/bin/*`)

| Keybinding | Action |
|---|---|
| `SUPER + V` | `~/.local/bin/clip_menu` |
| `SUPER + F11` | `~/.local/bin/record` |
| `SUPER + TAB` | `~/.local/bin/quick_settings` |
| `SUPER + A` | `~/.local/bin/waybar_toggle` |
| `SUPER + K` | `~/.local/bin/display_select` |
| `SUPER + U` | `~/.local/bin/toggle720p 0` |
| `SUPER + I` | `~/.local/bin/toggle720p 1` |
| `SUPER + Y` | `~/.local/bin/wallselect` |
| `SUPER + SHIFT + Y` | `~/.local/bin/wallmpvselect` |
| `SUPER + T` | `~/.local/bin/cava_manager --toggle` |

---

## 2) Clipboard

| Keybinding | Action |
|---|---|
| `SUPER + SHIFT + V` | `cliphist wipe && notify-send "Clipboard" "Clear All History"` |

---

## 3) Screenshot / Capture

| Keybinding | Action |
|---|---|
| `Print` | `grim -g "$(slurp)" - \| tee ~/Pictures/Screenshots/$(date +'%Y%m%d_%H%M%S').png \| wl-copy && swappy -f -` |
| `SUPER + P` | `grim -g "$(slurp)" - \| tee ~/Pictures/Screenshots/$(date +'%Y%m%d_%H%M%S').png \| wl-copy && swappy -f -` |
| `SUPER + SHIFT + P` | `grim - \| tee ~/Pictures/Screenshots/$(date +'%Y%m%d_%H%M%S').png \| wl-copy && swappy -f -` |

---

## 4) Apps / Launchers

| Keybinding | Action |
|---|---|
| `SUPER + Q` | `kitty` |
| `SUPER + E` | `nemo` |
| `SUPER + B` | `zen-browser &` |
| `SUPER + R` | `rofi -show drun` |
| `SUPER + .` | `rofi -show emoji -modi emoji` |
| `SUPER + N` | `swaync-client -t -sw` |

---

## 5) Window Management

| Keybinding | Action |
|---|---|
| `SUPER + C` | `killactive` |
| `SUPER + W` | `togglefloating` |
| `SUPER + F` | `fullscreen 1` |
| `SUPER + SHIFT + F` | `fullscreen 0` |
| `SUPER + X` | `pseudo` *(dwindle)* |
| `SUPER + Z` | `togglesplit` *(dwindle)* |

---

## 6) Focus Movement

| Keybinding | Action |
|---|---|
| `SUPER + Left` | `movefocus l` |
| `SUPER + Right` | `movefocus r` |
| `SUPER + Up` | `movefocus u` |
| `SUPER + Down` | `movefocus d` |

---

## 7) Workspaces

| Keybinding | Action |
|---|---|
| `SUPER + 1..9` | `workspace 1..9` |
| `SUPER + 0` | `workspace 10` |
| `SUPER + SHIFT + 1..9` | `movetoworkspace 1..9` |
| `SUPER + SHIFT + 0` | `movetoworkspace 10` |
| `SUPER + mouse_up` | `workspace e+1` |
| `SUPER + mouse_down` | `workspace e-1` |
| `SUPER + SHIFT + Up` | `workspace e-1` |
| `SUPER + SHIFT + Down` | `workspace e+1` |

---

## 8) Special Workspace (Scratchpad)

| Keybinding | Action |
|---|---|
| `SUPER + S` | `togglespecialworkspace magic` |
| `SUPER + SHIFT + S` | `movetoworkspace special:magic` |
| `SUPER + Grave` | `togglespecialworkspace minimized` |

---

## 9) Mouse (Move / Resize)

| Keybinding | Action |
|---|---|
| `SUPER + mouse:272` | `movewindow` |
| `SUPER + mouse:273` | `resizewindow` |

---

## 10) Display / Night light

| Keybinding | Action |
|---|---|
| `SUPER + L` | `hyprsunset --temperature 3000` |
| `SUPER + SHIFT + L` | `pkill hyprsunset` |

---

## 11) Laptop Keys (Audio / Brightness)

| Keybinding | Action |
|---|---|
| `XF86AudioRaiseVolume` | `wpctl set-volume @DEFAULT_AUDIO_SINK@ 2%+` |
| `XF86AudioLowerVolume` | `wpctl set-volume @DEFAULT_AUDIO_SINK@ 2%-` |
| `XF86AudioMute` | `wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle` |
| `XF86MonBrightnessUp` | `brightnessctl set +2%` |
| `XF86MonBrightnessDown` | `brightnessctl set 2%-` |
| `XF86KbdBrightnessUp` | `brightnessctl -d *::kbd_backlight set +33%` |
| `XF86KbdBrightnessDown` | `brightnessctl -d *::kbd_backlight set 33%-` |

---

## 12) Media Keys (playerctl)

| Keybinding | Action |
|---|---|
| `XF86AudioNext` | `playerctl next` |
| `XF86AudioPrev` | `playerctl previous` |
| `XF86AudioPlay` | `playerctl play-pause` |
| `XF86AudioPause` | `playerctl play-pause` |