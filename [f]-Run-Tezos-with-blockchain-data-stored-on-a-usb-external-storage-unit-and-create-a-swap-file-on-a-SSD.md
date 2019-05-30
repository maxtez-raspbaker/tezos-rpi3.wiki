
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

Make sure the external drive is tuned for best performance as describe in the [UPDATES page]()
The existing blockchain data in the default location should be copied in the new external unit:\
`cp -a /home/<user>/.tezos-node /media/hd`

and the default data folders _./.tezos-node/store_ and _./.tezos-node/context_ should be deleted, e.g. `rm -rf /home/<user>/.tezos-node/store`.

It is easier to keep the _config.json_ file in the original location _./tezos-node_ (otherwise the new location has to be provided running the program _tezos-node_ using the flag `--config-file=<new location>`). The following line should be added to the file _config.json_ after the first curly bracket to define the new path of the folders that store the blockchain data:

_{_\
_"data-dir": "/media/hd/.tezos-node",_\
_......_

***

With an external SSD