
***

This is a mandatory setup to run Tezos on the mainnet network with RPI3.

**Use of a SSD is highly recommended (see 05/10/19 UPDATES)**

***

The default locations of the blockchain data are _./.tezos-node/store_ and _./.tezos-node/context_. With RPI3 Tezos performance increases dramatically when the data are stored in an external USB hard drive. Here is the info to make a smooth transition. Plug in the external drive and type `fdisk -l` to find out the location of the device. Assuming it is located in _/dev/sda_, the first step is to create a partition, as root/administrator, type:

`fdisk /dev/sda` \
then use option _n_ to create a new partition _/dev/sda1_. The new partition needs to be formatted (ext4 format, for better performance) with the command:

`mkfs.ext4 /dev/sda1`

Now it can be mounted, assuming the mounting point is _/media/hd_, the command is:

`mount -o noatime /dev/sda1 /media/hd`

Alternatively the disk can be automounted on boot by editing the following line to /etc/fstab:

`/dev/sda1 /media/hd ext4 defaults,noatime 0 2`

Since the storage unit has to be accessed by the <[]()user[]()>, privilege of the storage location needs to be changed from _root_ to <[]()user[]()>:

`chown <user> /media/hd`\
`chgrp <user> /media/hd`

Make sure the external drive is tuned for best performance as describe in the [UPDATES page](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bg%5D-UPDATES), it makes a huge difference!
    
The existing blockchain data in the default location should be copied in the new external unit:\
`cp -a /home/<user>/.tezos-node /media/hd`

and the default data folders _./.tezos-node/store_ and _./.tezos-node/context_ should be deleted, e.g. `rm -rf /home/<user>/.tezos-node/store`.

It is easier to keep the _config.json_ file in the original location _./tezos-node_ (otherwise the new location has to be provided running the program _tezos-node_ using the flag `--config-file=<new location>`). The following line should be added to the file _config.json_ after the first curly bracket to define the new path of the folders that store the blockchain data:

_{_\
_"data-dir": "/media/hd/.tezos-node",_\
_......_

***

With an external SSD it is much better (faster) to have the swap space on the external drive. Even though it is barely used while running Tezos, compilation of Tezos can be painful on RPI3, having the swap memory allocated on the SDD mitigates the hassle. Side note, during the recent protocol upgrade (004-Pt24m4xi), large portion of the swap on the SSD was used during the transition, but the node on the RPI3 stayed synced all the time. 

The SSD must be mounted on boot (see the instruction above here), in addition the original swap on the sd card should be removed. In /etc/fstab comment the line that looks like this (to comment the line add \#):     
_# UUID=a3249530-b6dc-41a4-b213-f85856a7ccb0 swap                    swap    defaults        0 0_

To add 2GB of swap assuming that the ssd is mounted on /media/hd, as root type:    
`dd if=/dev/zero of=/media/hd/swapfile bs=1024 count=2097152`

change the permission:       
`chmod 600 /media/hd/swapfile`

then setup the swap and bring it up:        
`mkswap /media/hd/swapfile`   
`swapon /media/hd/swapfile`  

finally add the following line in /etc/fstab to make the change permanent on boot:     
_/media/hd/swapfile  swap                    swap    defaults        0 0_

Using the command _free -m_ one can see that the _total swap_ should be 2048MB. With the additional 120MB of swap created by zram (see [page [b]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-(aarch64-armv8)-to-run-Tezos-starting-from-the-plain-OS-(revised-05-30-19))) the total swap space is 2168MB.