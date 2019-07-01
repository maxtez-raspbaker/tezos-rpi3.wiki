
More info about the purpose of this section can be found in [section [b] point F-25)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-%28aarch64-armv8%29-to-run-Tezos-starting-from-the-plain-OS-%28revised-05-30-19%29)

A different crontab instruction should be used, replace 

with 

If the ssh service is disabled, the easy way to upload/download data is using an external storage unit.
To access the external drive, as a root/superuser type:\
`fdisk -l`\
this command will show the device location of the USB drive, usually it is _/dev/sda_ or _/dev/sda1_. If the location is for example _dev/sda_ then type:\
`mount /dev/sda /media/hd`\
the content of the external drive can be accessed by moving in the following folder:\
`cd /media/hd`\
Files can be copied in/out of this location which is the entry point of the drive using the command _cp_. 
Before removing the external drive, it needs to be unmounted with the following command (typed from a location different than _/media/hd_):\
`umount /dev/sda`\


