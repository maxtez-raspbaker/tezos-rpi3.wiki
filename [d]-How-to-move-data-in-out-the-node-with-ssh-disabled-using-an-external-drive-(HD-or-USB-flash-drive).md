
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


