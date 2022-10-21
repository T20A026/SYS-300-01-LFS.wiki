# LFS Notes
## System Options

- VMWare Workstation 16

- Linux Mint 21 Cinnamon

-   6 Cores

-   16Gb RAM

-   1 30GB Disk (HOST)

-   1 20GB Disk(Target)

## Commands for Disk Partitioning

-   "cfdisk" for partition changes
-   Partitions:\
    ![image](https://user-images.githubusercontent.com/70958837/197111292-c2828bd6-7739-4e68-8df8-f6717ee228bc.png)
-   Set $LFS

-   echo "export LFS=/mnt/lfs" >> ~/.bashrc + source ~/.bashrc

-   mkfs.ext2 /dev/sdb2 -L LFSBOOT

-   mkfs.ext4 /dev/sdb3 -L LFSROOT

-   mkfs.ext4 /dev/sdb4 -L LFSHOME

-   mkswap /dev/sdb5