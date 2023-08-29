# Environment
* distro: Archlinux
* GUI
  * Wayland (termux-x11) on arch
  * KDE

# 1. Install termux and termux-x11
1. Install termux from f-droid
2. install termux-x11 from github

## Set up termux
```sh
termux-setup-storage
pkg update
pkg install proot-distro pulseaudio
```
### Audio
```sh
pulseaudio --start --load="module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1" --exit-idle-time=-1
pacmd load-module module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1
```

### Display
```sh
export DISPLAY=:0
termux-x11 :0 &
```

### Login distro
```sh
proot-distro login archlinux --user user --shared-tmp
```

## In Arch
### Install pakage for kde plasma desktop session
```sh
pacman -Syu
pacman -S vim pulseaudio networkmanager xorg plasma plasm-wayland-session
systemctl enable NetworkManager.service
```
### For X and pulseaudio server
```sh
export DISPLAY=:0
PULSE_SERVER=tcp:127.0.0.1
```
### Launch
Type below command on arch cli, then kde plasma will be appear on termux-x11
```sh
plasma_session
```
![Screenshot_20230830_034920_TermuxX11](https://github.com/archdsp/devenv/assets/30990812/fd55e6ca-bb93-4d61-af46-615784e46895)

# Reference

## In termux
* [How to install Arch Linux ARM on Android phone (Termux Proot-distro)](https://ivonblog.com/en-us/posts/termux-proot-distro-archlinux/)
