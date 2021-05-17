# TODO: general configuration for the Intel NUC

## How to enable-disable GUI desktop boot in Ubuntu 20.04
https://linuxconfig.org/how-to-disable-enable-gui-on-boot-in-ubuntu-20-04-focal-fossa-linux-desktop

REMEMBER: to enable graphic desktop:

```
sudo systemctl start gdm3
```

### How to switch to virtual consoles:
From https://askubuntu.com/questions/157617/reverting-from-ctrl-alt-f1

<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F1</kbd> to <kbd>F6</kbd> are the virtual consoles provided by the `getty`/`agetty` programs. 
<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F7</kbd> is the console where your X server is running. The GUI (Gnome/KDE or any other) runs over X.
So to get back into your GUI window manager: type: <br />

<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F7</kbd>

 or 

<kbd>Alt</kbd>+<kbd>F7</kbd>

or

<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F8</kbd>

---

[With 17.10 and newer][1], the login screen is on virtual terminal 1, and logged-in users' GUI sessions on VT2 and onwards. So, you may need to use <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F2</kbd> or <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F1</kbd> instead.