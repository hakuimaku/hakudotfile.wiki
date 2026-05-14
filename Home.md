# Welcome to the hakudotfile wiki!


### ⚠️ If you are using my dotfiles for your main desktop, please read the following important note:
Important note for configuration files (waybar, kitty, hyprlock, rofi, swaync): make sure to synchronize your edits with their corresponding **.in** files (e.g., `kitty.conf` == `kitty.conf.in`).

If you want to avoid any hassle, **edit the .in files instead of the standard ones.** Why? Because when you run `updatetheme`, it pulls the content from the `.conf.in` (or `.css.in`, etc.) files to override the `.conf` (or `.css`, etc.) files. This process is designed to ensure global font changes are applied consistently.

If you want to know how it works, please read updatetheme script (located at ~/.local/bin)