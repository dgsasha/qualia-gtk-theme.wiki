### Debian base >= 'bookworm' or Ubuntu base >= 22.04
**Also includes [bullseye-backports](https://backports.debian.org/Instructions/) or Debian branches like sid/testing**

```
sudo apt install sassc git ninja-build meson gnome-shell-extensions
```

### Debian base <= 'bullseye' or Ubuntu base <= 20.04
**Includes some Ubuntu based distros like elementaryOS 6 or Zorin OS**
```
sudo apt install sassc git python3-pip gnome-shell-extensions
```
```
pip install meson
```
If you get a message saying that `~/.local/bin` is not in PATH, you will have to log out and log back in before you proceed.