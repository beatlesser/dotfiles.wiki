## Check Firmware type
```bash
cat /sys/firmware/efi/fw_platform_size # 32bit or 64bit
```
## Connect NetWork
1. wired network
Wired network automatic connection, but also can use the data line to share the mobile phone network.
2. wireless network
```bash
iwctl # enter iwctl cmd
device list # list all devices
station wlan0 scan # scan wifi nearby
station wlan0 get-networks # list all wifi that is scaned
station wlan0 connect <wifi_name> # connct wifi
exit # exit iwctl cmd
```
3. test network status
```bash
ip a # check network connection infomation
ping www.bilibili.com # test if connection normal
```
## Enable NTP
```bash
timedatectl # check if [[ NTP service: active ]]
timedatectl set-ntp true # if not
```
## Update Mirrors Source
```bash
reflector -p https -a 12 -c cn --v --sort rate --save /etc/pacman.d/mirrorlist # protocol type is https, updated in 12h, cn source, sort by download rate
pacman -Sy # sync mirror source
```
## Disk Partition
1. check disk partition status
```bash
lsblk -pf # list all disk
fdisk -l /dev/<disk_name> # check a disk
```
2. start partition
```bash
cfdisk /dev/<disk_name> # partitioning
```
3. format the partition
```bash
lsblk -pf # check disk partition status
mkfs.fat -F 32 /dev/<efi_partition_name> # format EFI partition
mkfs.btrfs /dev/<root_partition_name> # format root partition
```
4. create btrfs subvolume
```bash
mount -t btrfs /dev/<root_partition_name> /mnt # mount root partition to /mnt
btrfs subvolume create /mnt/@ # root subvolume
btrfs subvolume create /mnt/@home # home subvolume for home dir
btrfs subvolume create /mnt/@swap # swap subvolume for sleep
btrfs subvolume list /mnt # check subvolumes under /mnt
umount /mnt # umount /mnt for formal mount
```
5. formal mount
```bash
mount -t btrfs -o subvol=/@,compress=zstd /dev/<root_partition_name> /mnt # mount root partition
mount --mkdir -t btrfs -o subvol=/@home,compress=zstd /dev/<root_partition_name>  /mnt/home # mount home partition
mount --mkdir -t btrfs -o subvol=/@swap,compress=zstd /dev/<root_partition_name> /mnt/swap # mount swap partition
mount --mkdir /dev/<efi_partition_name> /mnt/boot # mount efi partition
btrfs filesystem mkswapfile --size 4g --uuid clear /mnt/swap/swapfile # create a 4GB swapfile
swapon /mnt/swap/swapfile # enable swapfile
df -h # check mount status
free -h #check swapfile status
```
## System Installation
```bash
pacstrap -K /mnt base base-devel linux linux-firmware btrfs-progs networkmanager neovim sudo # install neccessary software
pacstrap /mnt amd-ucode # amd cpu alternative
pacstrap /mnt intel-ucode # intel cpu alternative
```
## Generate Fstab
```bash
genfstab -U /mnt > /mnt/etc/fstab
```
## Change Root
```bash
arch-chroot /mnt # enter system 
```
## Setup Timezone
```bash
timedatectl set-timezone Asia/Shanghai # set timezone
hwclock --systohc # adjustment time error
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime # setup localtime 
```
## Local Settings
```bash
nvim /etc/locale.gen # find en_US.UTF-8 and zh_CN.UTF-8, uncomment them
locale-gen # generate locale
echo 'LANG=en_US.UTF-8' > /etc/locale.conf # setup system language
echo '<hostname>' >  /etc/hostname # setup a hostname you like
```
## Install Bootloader
1. UKI
- setup kernel params
```bash
mkdir /etc/cmdline.d # for kernel read params
echo 'root=UUID=<your_root_partition_UUID> rw rootflags=subvolid=256 quiet' > /etc/cmdline.d/root.conf # tell kernel where is root mount point
echo 'nowatchdog ' > /etc/cmdline.d/watchdog.conf # disable watchdog
echo 'modprobe.blacklist=sp5100_tco' >> /etc/cmdline.d/watchdog.conf # amd cpu alternative
echo 'modprobe.blacklist=iTCO_wdt' >> /etc/cmdline.d/watchdog.conf # intel cpu alternative
```
- modify .preset files
```bash
nvim /etc/mkinitcpio.d/<linux-kernel>.preset
```
Un-comment (i.e. remove #) the PRESET_uki= parameter for each item in PRESETS=

Optionally, comment out PRESET_image= to avoid storing a redundant initramfs-*.img file

Optionally, add or un-comment the --splash parameter to each PRESET_options= line for which you want to add a splash image
- build the UKIs
```bash
mkdir -p esp/EFI/Linux # for uki files
mkinitcpio -p <linux-name> # generate uki from preset 
```
- setup directly boot from UKI
```bash
pacman -S efibootmgr # install efibootmgr for setting boot entry
efibootmgr --create --disk /dev/<disk_name> --part <partition_number> --label "<label_you_like>" --loader '\EFI\Linux\<linux_name>.efi' --unicode # add boot entry
```
## Enable Network Service
```bash
systemctl enable NetworkManager # enable network
```
## In The End
```bash
passwd # setup password of root user
exit # exit system
reboot # reboot computer
```