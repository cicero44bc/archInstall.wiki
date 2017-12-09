## Arch Install

Backup EFI partition / whole system.

### Set keymap to UK.

Check if this is not permanent - https://wiki.archlinux.org/index.php/Keyboard_configuration_in_console

    loadkeys uk

### Setup NTP, set timezone and confirm time correct

    timedatectl set-ntp true
    timedatectl set-timezone Europe/London
    timedatectl status

### Configure Disk Encryption

Based on https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system#Btrfs_subvolumes_with_swap

### Create / & swap partitions (EFI already exists as we are dual booting).

Do via preferred partitioning app.

### Formatting LUKS partitions
    cryptsetup -s 512 luksFormat /dev/device
----Confirm keysize. This is for the / partition only, not swap.
    cryptsetup luksDump /dev/device to check everything is ok.

### Unlocking/Mapping LUKS partitions with the device mapper

    cryptsetup open --type luks /dev/device cryptroot 

### Backup using cryptsetup

Cryptsetup's luksHeaderBackup action stores a binary backup of the LUKS header and keyslot area:
    cryptsetup luksHeaderBackup /dev/<device> --header-backup-file /mnt/<backup>/<file>.img
where <device> is the partition containing the LUKS volume.

### Format mapped device

The Btrfs default blocksize is 16KB. To use a larger blocksize for data/metadata, specify a value for the nodesize via the -n switch as shown in this example using 16KB blocks:

    mkfs.btrfs -L cryptRoot -n 16k /dev/mapper/cryptroot

--- Confirm if 16k is enough, format returns message about 'skinny-metadata'.

### Actions re EFI - TBC

### Install base packages - Confirm package list

    pacstrap /mnt base

## To Do

* Backup cryptheader - https://wiki.archlinux.org/index.php/Dm-crypt/Device_encryption#Backup_and_restore
* Dual Boot Windows 10
* i3 Gaps
* Notifications like notify-send
* i3 Key Mapping - look for inspiration
* * Map keys two buttons for DPI multiplier - make things bigger and smaller on screen as required.
* * Highlight current window - Opaque and rest semi transparent? Border possible somehow?
* i3 Top bar
* Icons
* Create work spaces
* Set default workspaces to open on
* Create scratch pad (?) popup terminal where needed adhoc
* dmenu theme or swap out
* Lock screen
* Fonts
* vim
* zsh
* btrfs?
* Battery performance tweaks - TLP? https://wiki.archlinux.org/index.php/TLP
* GPU tweaks
* All from https://wiki.archlinux.org/index.php/Dell_XPS_15_(9550)
* http://snapper.io/
* Take a recovery image, encrypt it - store locally? Store on remote server and set clonezilla as boot option?
* Another password protected nix part to allow for recovery? - Use snapper
* Install ntfs-3g - Desirable added feature set.
* Install support for other file systems.
* i3 VLC window on all workspaces? Like PIP but fitted?
* Anti theft / tracking / thief ID solution
* Is there anything like a program menu in i3?
* Encrypted FS and plausible deniability booting into other OS?
* IRC client? IM workspace featuring FB Messenger, WhatsApp Web.
* Mail Client
* Emergency kill switch / kb combo / lock down
* Secure boot - https://wiki.archlinux.org/index.php/Secure_Boot
* Boot Tails and Kali
* /tmp (and any others) ramdisk

Script all of the above.

### Sources

* ~Arch Wiki; Installation Guide - https://wiki.archlinux.org/index.php/installation_guide
* Arch Wiki; Dual Booting - https://wiki.archlinux.org/index.php/Dual_boot_with_Windows
* Arch Wiki; Disk Encryption Reference - https://wiki.archlinux.org/index.php/disk_encryption
* Arch Wiki; Disk Encryption HowTo - https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system
* https://wiki.archlinux.org/index.php/Dell_XPS_15
* https://wiki.archlinux.org/index.php/Dell_XPS_15_(9550)
* https://github.com/MatMoul/archfi
* https://github.com/helmuthdu/aui