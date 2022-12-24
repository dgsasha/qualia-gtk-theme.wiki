Run this command once to let all Flatpak apps access the themes:
```
flatpak override --user --filesystem=xdg-config/gtk-4.0 --filesystem=xdg-data/themes
```
This will only work if you install the themes in `~/.local/share` or if you use the default install location.