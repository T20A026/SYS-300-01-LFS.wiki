# LFS Notes
## System Options

- VMWare Workstation 16

- Linux Mint 21 Cinnamon

-   6 Cores

-   16Gb RAM

-   1 30GB Disk (HOST)

-   1 20GB Disk(Target)

## Commands for Disk Partitioning

-   /etc/fstab for Automount

-   IF Drive is sda not sdb reboot

-   Make sure to define superblocks

-   mkfs.ext2 /dev/sdb2 -L LFSBOOT

-   mkfs.ext4 /dev/sdb3 -L LFSROOT

-   mkfs.ext4 /dev/sdb4 -L LFSHOME

-   mkswap /dev/sdb5