***
****05/10/2019****: With the release of the new linux kernel 5.x.x, there are different scheduler options available. It matters because tuning the scheduler parameters improve the disk I/O performance (see previous 03/27/2019 update). 
To see the available scheduler:\
`cat /sys/block/sda/queue/scheduler`\
we choose "none":\
`echo none > /sys/block/sda/queue/scheduler`

then increase the max size of the logical sectors:\
`echo 16384 > /sys/block/sda/device/max_sectors`\
and the actual size:\
`echo 8192 > /sys/block/sda/device/queue/max_sectors_kb`

the parameter "nr_request is now by default set to 1, no need to change it.
Just decrease the default value of read_ahead_kb:\
`echo 0 > /sys/block/sda/device/queue/read_ahead_kb`

These changes are still non permanent, they need to be set again after each restart of the machine.

+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Should we use an external SSD to store Tezos data in /.tezos-node? [ABSOLUTELY YES!](http://bit.do/eR3ou)

Even though RPI3 has only USB2 ports, R/W on the SSD is x ~5-7 faster than on an average HDD.\
The disk tuning outlined above here still applies. Make sure also that the parameter "rotational" is set to 0 (for SSD):\
`cat /sys/block/sda/queue/rotational`\
in case the value is 1, it should be changed:\
`echo 0 > /sys/block/sda/queue/rotational`


***
****03/27/2019****: A dramatic improvement of the RPI3 performance running Tezos can be achieved by tuning the external HDD I/O.
Assuming that the changes outlined in the previous post ****01/04/2019**** (revised 01/27/19) have been already applied,
the following steps should be added:

In the next steps the external HDD is labelled _sda_ and is mounted on _/media/hd_, first unmount the HDD, as a root type:\
`umount /media/hd`

then type:\
`echo 8192 > /sys/block/sda/device/max_sectors`\
(default _max\_sectors_ is 240)\
and mount back the external HDD:\
`mount -o noatime /dev/sda1 /media/hd`

then add the following changes:\
`echo 4096 > /sys/block/sda/device/queue/max_sectors_kb`\
`echo 8 > /sys/block/sda/device/queue/nr_requests`\
`echo 0 > /sys/block/sda/device/queue/read_ahead_kb`\
(default values are: 120 for _max\_sectors\_kb_; 128 for _nr\_requests_ and 128 for _read\_ahead\_kb_) 

and\
`echo noop > /sys/block/sda/queue/scheduler`

Now the Tezos node on the mainnet can be started and the baker and endorser daemons should be launched after the node has been synced. 
Tezos will keep running very smoothly with no delay or performance loss. 

With the exception of the scheduler change, the above modifications are non permanent, at the next reboot of the RPI3 the default values are restored automatically. 
The `udev` daemon can create permanent new rules for the USB device, more on this will follow at a latter time.

***
****01/04/2019**** (revised 01/27/19): The current Tezos on the mainnet is quite demanding in terms of memory and disk I/O resources. Until the new release that hopefully will mitigate the problem, here are few hints to keep the RPI3 node synced while running the baking/endorsing daemons.

* apply the kernel parameters listed on [page [b]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-(aarch64-armv8)-to-run-Tezos-starting-from-the-plain-OS-(revised-01-27-19)), point F-21)
* enable zram (point F-18)
* use the parameters listed in the _config.json_ file shown on the same page, point F-22) 
* modify the _fstab_ file, points F-18 and F-23 (set the flag _-o noatime_ for the root filesystem and disable the physical swap).
* mount the external storage unit with the flag _-o noatime_ (see [page [f]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit))
* disable the journal feature on the ext4 filesystem of the external data storage unit. With the unmounted storage unit, type as a root:\
`tune2fs -O ^has_journal /dev/sda1`\
assuming the storage ext4 filesystem is _/dev/sda1_. Then type the following to check that the filesystem is ok:\
`e2fsck -f /dev/sda1`\
and mount the device as usual (see [page [f]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit)):\
`mount -o noatime /dev/sda1 /media/hd`\
assuming the mounting point is _/media/hd_. Now typing `mount` the device should be listed like this:\
_/dev/sda1 on /media/hd type ext4 (rw,noatime,block_validity,delalloc,nojournal..........._

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This is a permanent change that can be reversed by repeating the procedure starting with the command:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`tune2fs -O has_journal /dev/sda1`

* start the baking and endorsing daemons ONLY after the node is fully synced (to find out, use the command `./tezos-client bootstrapped`)

* sometimes clearing the cache memory, dentries and inodes helps to put the node on the right path\
`sync ; echo 3 > /proc/sys/vm/drop_caches`

Note: at the present time, the zeronet network is out of reach, the RPI3 cannot sync with the zeronet blockchain that moves 3X faster than the mainnet (pending further news, it is not a dead end yet).

***
****11/25/2018****: Mainnet new protocol (tag: 003_PsddFKi3) will replace the old one (002-PsYLVpVv) starting from block 204762. See Tezos official note [here](http://tezos.gitlab.io/mainnet/protocols/003_PsddFKi3.html#how-to-apply-the-patch), and updated instructions on [page [c]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-mainnet-and-zeronet-(revised-11-24-18))
***

****11/22/2018****: Simple instructions to update (synchronize) the local Tezos repository on the RPI3 (mainnet or zeronet branch), see [page [c]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-mainnet-and-zeronet-(revised-11-24-18)).

***
****11/09/2018****: There have been reports of problems during booting, the screen going black with no further video output. The problem seems to be not specific to any particular OS. The excellent post on Reddit by u/AtmosFear explains [how to fix this issue](https://old.reddit.com/r/tezos/comments/92ynl1/tezos_client_installation_issues_on_raspberry_pi/).      
If this is not the first initiation of the OS, the booting process does get to the end, the problem is just the lost video signal. If the RPI3 was previously set to allow ssh access, the remedy posted by u/AtmosFear can be also applied from a remote machine without the need to use a second display.    
The solution seems to work well also for a different problem, the X11 windows (Motif) occasionally may freeze. The solution outlined here is also reported [on page [b]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-(aarch64-armv8)-to-run-Tezos-starting-from-the-plain-OS-(revised-01-27-19)).

***
****11/04/2018****: As the blockchain keeps growing (~29GB currently), the use of an external SD card to store the data is not more economically viable. The following storage setup has been tested for about a couple of weeks:  
- 3.5 hard disk, 500GB, Serial ATA III, data transfer 6Gb/s, 7200rpm, buffer 32 MB (~€35)
- SATA/USB adapter with external power unit (external power needed only for 3.5 HDD) (~€10)

so far the system is extremely effective, the nodes are up to speed, no delays or any other trouble. 
There is only one precaution to avoid compromising the stored data. When the node is stopped, type the command `sync` (twice) to make sure all the data in the cache/ram/buffer are transferred to the physical drive.

***
****09/24/2018****: The problems to keep the RPI3 synced and fully functional on the mainnet network are solved by simply store the blockchain data on an external USB storage device, either an HDD or a SD card with a USB card reader. The improvement of the Tezos performance on RPI3 is outstanding. It is still unclear whether it is because the blockchain date are stored on a different filesystem, or partition or entirely separate physical device (more tests are needed).

The setup of the external storage unit is fairly simple, see [page [f]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit)

***
****09/01/2018****: RPI3 B+ seems to be supported by the latest Fedora OS and other major linux distros, as well the latest kernel and firmware. Although it has been reported by some users a problem during the first boot which may be related to the video connection. Best solution so far is to try booting few times, wait for a minute or two before trying again. Once the boot is completed, expand the image file to take the full SD card space, and upgrade the OS immediately with `dnf upgrade` and the firmware with `rpi-firmware-update`

***
****09/01/2018****: At the moment (Sep/01), RPI3 is not doing well on the betanet. Here is a summary report for RPI3 B on the betanet and zeronet networks with aarch64/armv8 and aarch32/armv7 Fedora OS.

**aarch64**\
_Betanet:_ The tezos node runs without too many errors but the performance is extremely sluggish, the chain moves inconsistently over time, for example, nothing happens for 2-4 minutes then it advances all at once, which means that baking/endorsing is not possible because the operations run of time (not in sync with the top head). It is a problem that started about a couple of weeks ago, before then, the baking and endorsing operations were quite successful.\
_Zeronet:_ Tezos is working well, including baking/endorsing. Why such difference with the betanet? possibly because at the present time the chains is ~1/2 smaller, or maybe some new tezos software improvements not yet pushed on the betanet.

**aarch32:**\
_Betanet:_ it seems to work better, more responsive but for some reasons the node cannot be synced. It is not related to the  internet speed. I think it means that the RPI3 simply cannot perform fast enough. As far as I can tell the problem is not the cpu or the write/read speed on the SD card, but the load/unload of the cache/buffer memory.\
_Zeronet:_ same as for aarch64, almost all good, fast and responsive, baking/endorsing both work well, but there is one issue, for some reason the tezos-baker crashes with different kind of errors at random times, sometimes after 1 hr, sometimes after longer time but never while baking a block. It could be a problem related to the SD card that is wearing out (read/write failure).


***
<!---
****07/19/2018****:  The file _zero-chain071718.zip_ includes the blockchain data from the zeronet network (dated 07/17/18).
This may save some time for a new node on the zeronet starting to sync from time zero. As a user type:

`wget https://www.dropbox.com/s/3d95vm4e1ygh5zw/zero-chain071718.zip`

then\
`unzip zero-chain071718.zip`

will extract two "data.mdb" files and put them in _/home/<[]()user[]()>/.tezos-node/store_ and _/home/<[]()user[]()>/.tezos-node/context_
***
-->