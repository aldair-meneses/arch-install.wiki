# Set up keyboard layout as ABNT in Arch Linux

This config is used to make the keyboard preferences persistent when I'm using i3-gaps, a tiling window manager. 
To set this layout in another Desktop Environment, I recommend using the Desktop Environment own GUI tool.

## Xorg Keyboard configuration

To set the ABNT keyboard layout, create a new file in `/etc/X11/00-keyboard-conf`
and insert the lines below in the file created. 
```sh
Section "InputClass"
        Identifier "system-keyboard"
        Option "XkbLayout" "br"
        Option "XkbVariant" "abnt2"
EndSection
```
Just reboot the system and the config will be applied in the next session.