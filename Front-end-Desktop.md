<img src="https://image.flaticon.com/icons/svg/2482/2482403.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/888/888929.svg" width="100px" height="100px"/>


# Front-end Desktop

## Ubuntu Desktop Environment

This section aims to install different linux desktop environments in your Raspberry Pi board. This works when you install a third-party linux-based operating system in your Pi. **I have never tested these commands** on a Pi with Raspbian on it.

### Installing a Desktop Environment

1. Use one of the following commands to install a desired Ubuntu desktop environment:
```cli
sudo apt install ubuntu-desktop
sudo apt install ubuntu-bungie-desktop
sudo apt install lubuntu-desktop
sudo apt install xubuntu-desktop
```

**Note**: If it asks for a display manager, select the bottom or last option.

2. Reboot board
```cli
shutdown -r now
```

3. If desktop GUI does not starts upon boot, start it manually as follows:
```cli
startx
```

4. Upon boot, at the login screen and **select the desktop session you just installed**.

5. BOOMSHAKALAKA!