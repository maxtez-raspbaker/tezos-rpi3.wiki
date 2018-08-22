
***

The procedure to clone the SD card with Fedora OS(aarch32/armv7) + Tezos is rather simple. With [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) and a card reader the image can be created on an external hard drive.
The image takes the size of the SD card, regardless of the space effectively used on the SD card. The exact size of the image may vary and sometimes it is not possible to copy the image "as is" on a new SD card even of the same size. To shrink the image, the best utility that I tried is [PiShrink](https://github.com/Drewsif/PiShrink), however it works only on a linux system. The external hard drive with the image has to be mounted on the linux machine, the script PiShrink then can be used with the image file which will be overwritten by a smaller one. It works flawlessly for images of Fedora OS(aarch32/armv7) + Tezos.
Once the new image is booted up on a RPI3, as a root/superuser the mandatory commands to expand the partitions are:\
`growpart /dev/mmcblk0 4`\
and\
`resize2fs /dev/mmcblk0p4`  

***

With Fedora OS(aarch64/armv8) + Tezos unfortunately PiShrink doesn't work because the partitioning of the OS is slightly different. Other script or programs don't work either. The only working method that I am aware of is the following.
First create the image file on an external hard drive using [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/). Then on a linux machine the following procedure should be applied as a root/administrator.\
First type:\
`fdisk -l`\
to find the assigned location for the hard drive (in the following example it is /dev/sda1). Then mount the hard drive with:\
`mount /dev/sda1 /media/hd`\
in this example the mounting point is assumed to be /media/hd. Now type:\
`losetup -f`\
and\
`losetup /dev/loop0 /media/hd/RPI3-BACKUP/test.img`\
where _test.img_ is the image file located in the hard drive under the folder RPI3-BACKUP. Now type:\
`partprobe /dev/loop0`\
`e2fsck -f /dev/loop0p5`\
`resize2fs -M /dev/loop0p5`\
The last command will resize the filesystem to the minimum, it takes few minutes and the output is something like this:

 _resize2fs 1.44.2 (14-May-2018)_\
 _Resizing the filesystem on /dev/loop0p5 to 2386648 (4k) blocks._\
 _fdisk -l /dev/loop0The filesystem on /dev/loop0p5 is now 2386648 (4k) blocks long._

The number `2386648` (or whatever # is the outcome of the command) should be remembered for later use.\
The command:\
`fdisk -l /dev/loop0`\
gives an overview of the partitioning of the OS inside the image file, the output is something like this:

 _Disk /dev/loop0: 29.8 GiB, 32026639872 bytes, 62552031 sectors_\
 _Units: sectors of 1 * 512 = 512 bytes_\
 _Sector size (logical/physical): 512 bytes / 512 bytes_\
 _I/O size (minimum/optimal): 512 bytes / 512 bytes_\
 _Disklabel type: dos_\
 _Disk identifier: 0x1235deb0_

 _Device       Boot   Start      End  Sectors  Size Id Type_\
 _/dev/loop0p1 *       2048   342015   339968  166M  6 FAT16_\
 _/dev/loop0p2       342016  2439167  2097152    1G 83 Linux_\
 _/dev/loop0p3      2439168  3487743  1048576  512M 82 Linux swap / Solaris_\
 _/dev/loop0p4      3487744 62552030 59064287 28.2G  5 Extended_\
 _/dev/loop0p5      3489792 62552030 59062239 28.2G 83 Linux_

now partition 4 (and 5) needs to be removed with:\
`parted /dev/loop0 rm 4` (remove partition 4)\
(parted /dev/loop0 rm 5 is not needed because removing partition 4 automatically removes 5 as well)\
A new partition with smaller size can now be created with:\
`parted /dev/loop0 mkpart extended 3487744s 22580928s`

where `3487744s` is the starting sector of partition 4 (as seen using the command _fdisk -l_) and `22580928s` is simply:\
_3487744  + 2386648 * 8 = 22580928_\
and _2386648_ is the size of the filesystem after being reduced using the command _resize2fs -M_.

A similar command should be applied for partition 5:\
`parted /dev/loop0 mkpart primary ext4 3489792s 22582976s`\
note the starting sector is slightly different than for partion 4 (_3487744s_ versus _3489792s_) therefore the end sector is slightly shifted (_22582976 = 3489792 + 2386648 * 8_).\
The command to create partition 5 sometimes does not work, with a warning about an "invalid token", then an iterative input is automatically triggered. The following info should be provided:

_partition: logical_\
_type: ext4_\
_start: 3489792s_\
_end: 22582976s_

(at the request if it is acceptable, the answer is yes). Now type again:\
`resize2fs /dev/loop0p5`\
`e2fsck -f /dev/loop0p5`\
and find out that the new partition is correct with:\
`fdisk -l /dev/loop0`\
the output is something like this:

 _Disk /dev/loop0: 29.8 GiB, 32026639872 bytes, 62552031 sectors_\
 _Units: sectors of 1 * 512 = 512 bytes_\
 _Sector size (logical/physical): 512 bytes / 512 bytes_\
 _I/O size (minimum/optimal): 512 bytes / 512 bytes_\
 _Disklabel type: dos_\
 _Disk identifier: 0x1235deb0_

 _Device       Boot   Start      End  Sectors  Size Id Type_\
 _/dev/loop0p1 *       2048   342015   339968  166M  6 FAT16_\
 _/dev/loop0p2       342016  2439167  2097152    1G 83 Linux_\
 _/dev/loop0p3      2439168  3487743  1048576  512M 82 Linux swap / Solaris_\
 _/dev/loop0p4      3487744 22580928 19093185  9.1G  f W95 Ext'd (LBA)_\
 _/dev/loop0p5      3489792 22580928 19091137  9.1G 83 Linux_

Now the image file can be reduced accordingly with:\
`truncate --size=$[(22580928+1)*512] /media/hd/RPI3-BACKUP/test.img`\
where 22580928 is the last sector of the last partition (5).

One final step is to replace the type of partition 4 (from _W95 Ext'd (LBA)_ to _extended_). To do this type:\
`fdisk /dev/loop0`\
then the iterative input is the following:\
_t_ (change partition type)\
_4_ (partition number)\
_5_ (partition type, extended)\
_w_ (write table and quit)

The last two commands are:\
`partprobe /dev/loop0`\
`losetup -d /dev/loop0`

this is it, the external drive now can be removed with `umount /media/hd`.
The content of the image is perfectly preserved (filesystems, partitions etc) and the file is considerably reduced. 
Now the shrunk image can be written on a new SD card with [Etcher](https://etcher.io/) or any other program.
Once the new image is booted up on a RPI3, as a root/superuser the mandatory commands to expand the partitions are:\
`growpart /dev/mmcblk0 4`\
`growpart /dev/mmcblk0 5`\
and\
`resize2fs /dev/mmcblk0p5`



