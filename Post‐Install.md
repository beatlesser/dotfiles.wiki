## Setup Default Editor
```bash
sudoedit /etc/environment
```
Add following contents:
```bash
EDITOR=nvim
```
Since it is a global variable, you need to exit and log out
```bash
exit
```
## Create A Normal User
```bash
useradd -mG wheel <username> #add a user
passwd <username> # set password
visudo # uncomment '%wheel ALL=（ALL：ALL） ALL'
exit # logout
```
## Pacman Settings
- Enable 32bit Source
```bash
sudoedit /etc/pacman.conf
```
Remove the comments from the two lines related to [multilib]
```bash
[multilib]
Include = /etc/pacman.d/mirrorlist
```
Sync database
```bash
pacman -Syu
```
- Add Archlinuxcn Source
```bash
[archlinuxcn]
Server = https://mirrors.ustc.edu.cn/archlinuxcn/$arch
```
Sync database
```bash
sudo pacman -Syu archlinuxcn-keyring 
```
## AUR Helper
```bash
sudo pacman -S paru
```
## Fonts
```bash
sudo pacman -S noto-fonts noto-fonts-emoji # basic font
sudo pacman -S ttf-jetbrains-mono-nerd ttf-maplemono-nf-cn ttf-lxgw-wenkai-screen # alternative
```
## Audio And Video
```bash
sudo pacman -S sof-firmware alsa-ucm-conf alsa-firmware # firmware and config
sudo pacman -S pipewire wireplumber pipewire-pulse pipewire-alsa pipewire-jack # service and backward layer
systemctl --user enable --now pipewire pipewire-pulse wireplumber # start audio and video service
```
## PowerManager
```bash
sudo pacman -S power-profiles-daemon # switch power mode daemon
sudo systemctl enable --now power-profiles-daemon # start service
```
## Bluetooth
```bash
sudo pacman -S bluez bluez-utils blueman # manage bluetooth
sudo systemctl enable --now bluetooth # start service
```
## Input Method
- Installation
```bash
sudo pacman -S fcitx5-im
sudo pacman -S fcitx5-rime rime-ice-git
```
- Configuration
```bash
nvim ~/.local/share/fcitx5/rime/default.custom.yaml
```
default.custom.yaml:
```yaml
patch:
  # 仅使用「雾凇拼音」的默认配置，配置此行即可
  __include: rime_ice_suggestion:/
  # 以下根据自己所需自行定义
  __patch:
    menu/page_size: 5   #候选词个数
```






