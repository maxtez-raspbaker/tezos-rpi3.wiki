
The steps in this section follow as close as possible the setup of my Tezos nodes running on the mainnet (and zeronet), baking and endorsing are working on both chains!!

The ancient original instructions are still available [here](https://stackedit.io/viewer#!provider=gist&gistId=de093464b378455ed9a32958f4c57364&filename=RaspberryPI-Tezos.md)

***


The following instructions will prepare a Raspberry PI 3 Model B to run a Tezos node. The main features are:

- minimal amount of services running or installed. 
- no desktop environment like Gnome or KDE, just basic X windows (X11, Motif) to allow for opening multiple terminals on the screen.
- if necessary only ssh server will be available to access the machine remotely through a non-standard port, firewall enabled.
- setup of the DNS service and a domain for the Raspberry PI when the ISP assigns only a dynamic IP address for internet access.
- kernel setup and tezos configuration (_config.json_) tuned for minimal RAM usage (zram enabled)
- crontab scripts can be used to automatically restart tezos (not recommended at this stage)

(use of ssh is not recommended for security reasons. When the service is disabled the steps involving the setup of the ssh service can be skipped).

I try to provide detailed instructions (mainly on "how" rather than "why" of the various commands) assuming minimal knowledge of the subjects. Time to complete the project may vary depending on experience. Links to additional info are posted along the way. For further details and/or for better understanding of the various commands, web-browsing of the internet is the best option.
There is only one specific requirement before starting, that is to have some familiarity with a command-line based text editor for linux (some editors [here](https://www.tecmint.com/best-open-source-linux-text-editors/)). My editor of choice is Vi mainly because it is preinstalled in all linux distributions ([quick tutorial](https://www.tutorialspoint.com/unix/unix-vi-editor.htm)). 
I assume all this is in hand:

    - Raspberry Pi 3 Model B (model B+ should work as well, pending confirmation)
    - usb mouse and keyboard
    - monitor with HDMI port 
    - Raspberry Pi Power Supply 5V 3A (Micro USB) 
    - LAN internet connection to a internet modem/router
    - Micro SD card (some options [here](http://www.pidramble.com/wiki/benchmarks/microsd-cards))
    The one I have is a Samsung MB-MC32GA/EU 32GB EVO Plus Micro SD UHS-I Card (speed up to 95MB/s).
    - An additional Micro SD card (64GB or more) is needed to store the blockchain data using a USB card reader (alternatively an USB hard drive can be also used with an external power supply. This is a mandatory requirement to run Tezos on the mainnet network.

Similar steps can be applied using a different OS (e.g. Raspbian, Ubuntu, etc), the commands and the name of the packages may be slightly different.

***

F-1) Download fedora ARM minimal (aarch64/armv8) [here](https://alt.fedoraproject.org/alt/).
Write an image on the SD card using Etcher instructions [here](https://etcher.io/)

Install the SD card in the Raspberry Pi and power on. During the first boot the following steps should be executed:
1. setup the password for the root (also called superuser or administrator) 
2. create at least one user that will have access to the Raspberry PI
3. setup time zone

NOTE: unless explicitly mentioned, all the following commands, steps F-1) through F-15) should be typed as root (superuser). 
The first login should be as a user then to login as a root (superuser, administrator) type:

`su`

followed by the root password. 
(NOTE: I do not particularly like the use of the [`sudo` command](https://www.sudo.ws/intro.html))


***

F-2) [Enlarge the root partition](https://fedoraproject.org/wiki/Architectures/ARM/F26/Installation)

To expand Fedora (only for aarch64/armv8) over the entire available space of the SD card, type as a root:

`df -h`\
the above command will list the current size of the various filesystems. Then type:

`growpart /dev/mmcblk0 4`

`growpart /dev/mmcblk0 5`

`resize2fs /dev/mmcblk0p5`

then type again:\
`df -h`\
to see the applied changes.
***

F-3) List of active services ([link1](https://docs-old.fedoraproject.org/en-US/Fedora/18/html/System_Administrators_Guide/s1-services-running.html), [link2](https://fedoraproject.org/wiki/Systemd))

To get an overview of what is running on Fedora, type:

`systemctl list-units --type=service`

to disable the ssh service:

`systemctl disable sshd`


***

F-4) Define the local name of the machine

Type:

`hostnamectl set-hostname <name-of-the-machine>`

`hostnamectl status`

where <[]()name-of-the-machine[]()> is the name you have chosen for the Raspberry PI.


***

F-5) Installation and minimal setup of X11 (X windows) ([link1](https://ask.fedoraproject.org/en/question/92176/how-to-install-and-start-x-on-a-fedora-minimal-installation/), [link2](http://blog.mclaughlinsoftware.com/2015/06/09/fedora-x11-install/), [link3](https://itservices.usc.edu/unix/xwin/xwincustom/))

This will provide the environment to open multiple terminal shells with a beautiful GUI (the old school [Motif](https://en.wikipedia.org/wiki/Motif_(software))). First download and install some packages:

`dnf install xorg-x11-xinit motif xorg-x11-server-Xorg xterm libglvnd-egl xorg-x11-drv-libinput xorg-x11-drv-fbdev`

then change the directory:

`cd /etc/x11`

To list the content of the folder type:\
`ls`\
or alternatively: \
`ls -l`

With the editor of choice open the file _Xresources_ and at the end of the file add the following text to configure a bit the terminal shells in X windows (NOTE: to use the vi editor just type vi Xresources):

_xterm\*vt100\*Geometry: 120x40+0+0_\
_xterm*Background: black_\
_xterm*Foreground: white_\
_xterm*Savelines: 2000_

then in /etc/X11/xinit edit the file _xinitrc_ and after the following line _". /etc/X11/xinit/xinitrc-common"_ 
add this instruction:

_exec /usr/bin/mwm_

To start X windows type as a user (not root):

`startx`

(to copy and paste text in X windows: copy-> highlight the text holding the left button of the mouse, paste-> press the central button of the mouse, text will be passed at the location of the cursor).

**NOTE**: X windows may occasionally freeze or stop working. The problem seems to be related to the vc4 graphic driver. The solution is similar to the one needed to avoid the black screen during booting (thanks to [u/AtmosFear on Reddit](https://old.reddit.com/r/tezos/comments/92ynl1/tezos_client_installation_issues_on_raspberry_pi/)). As a root on /etc/modprobe.d/ create a new file _blacklist-vc4.conf_ and add the following line _blacklist vc4_. Also make sure that the following line _GRUB_CMDLINE_LINUX="rd.driver.blacklist=vc4"_ is included in the file _/etc/default/grub_.

**NOTE-2**: One can also simply run the various tezos programs on different console/terminals skipping the X-windows/GUI altogether. Just use Ctrl-Alt-F1, Ctrl-Alt-F2, Ctrl-Alt-F3, etc... to interact with different terminals (It has been tested and it works!). A more elegant and effective solution is to use [Tmux](https://wiki.archlinux.org/index.php/tmux) or similar shell terminals multiplexing.
***

F-6) Install few more packages ([link1](https://fedoraproject.org/wiki/Networking/CLI), [link2](https://docs-old.fedoraproject.org/en-US/Fedora/11/html/Security_Guide/sect-Security_Guide-Server_Security-Verifying_Which_Ports_Are_Listening.html), [link3](https://hackertarget.com/nmap-cheatsheet-a-quick-reference-guide/))

Type:

`dnf install nmap policycoreutils-python-utils crontabs`

check the status of the network and turnoff the wifi connection (for security reason):

`nmcli general status`\
`nmcli device status`

`nmcli radio wifi off`\
`nmcli radio wwan off`

to look for open ports:

`nmap -sT -O localhost`

To disable completely bluetooth (and wifi) on boot, edit the file _/boot/efi/config.txt_ and add
the following lines (first line for bluetooth, second line for wifi): 

_dtoverlay=pi3-disable-bt_\
_dtoverlay=pi3-disable-wifi_


***

F-7) Get familiar with the firewall and change default access port number of the SSH service** ([link1](https://fedoraproject.org/wiki/Firewalld?rd=FirewallD), [link2](http://linux.rofer.me/2016/12/changing-ssh-port-on-fedora-25.html))

For an overview:

`firewall-cmd --list-all-zones`

or type this to list the ports that are open in the zone called public:

`firewall-cmd --zone=public --list-ports`

If the ssh service is needed, it should be set with an unconventional port, for example 19899:

`firewall-cmd --permanent --zone=public --add-port=19899/tcp`

then restart the service:

`systemctl restart firewalld`

Few more changes are needed for the ssh service to use the new port. In case a port needs to be removed, type:

`firewall-cmd --permanent --zone=public --remove-port=19899/tcp`


***

F-8) [Add the new port for ssh to SELinux](https://fedoraproject.org/wiki/SELinux/semanage)

Please note, use of Selinux creates sometimes problems with tezos.

To add the new port:

`semanage port -a -t ssh_port_t -p tcp 19899`

If the port is already defined by default, replace -a with -m and type instead:

`semanage port -m -t ssh_port_t -p tcp 19899`

If needed, to delete the port:

`semanage port -d -t ssh_port_t -p tcp 19899`

and to check the status:\
`semanage port -l |grep ssh_port_t`

or:\
`sestatus`

If SElinux is causing troubles, edit the file _selinux_ located in /etc/sysconfig and replace _enabled_ with _disabled_ or _permissive_. Restart the machine after the change. In alternative type:

`setenforce 0` (set temporary permissive status, after reboot it will return to the state defined in the _selinux_ file)  

***

F-9) [Changes in the configuration file of the service enabling the SSH server](https://www.server-world.info/en/note?os=Fedora_25&p=ssh)


In /etc/ssh use the editor to open the file _sshd_config_. The following lines should be present in the file:

_port 19899_\
_passwordAuthentication yes_\
(NOTE: set no for passwordAuthentication after authorized_keys is copied in /home/max/.ssh, see details here below)\
_permitrootlogin no_\
_permitemptypassword no_\
_AllowUsers <[]()name-user[]()>_\
(NOTE: <[]()name-user[]()> is the name of the user that was created during the first installation) \
_pubkeyauthentication yes_\
_challengeresponseauthentication no_

Restart the service:\
`systemctl restart sshd`

To disable the ssh service:\
`systemctl disable sshd`

If the ssh service is allowed only within a local network, the following lines should be present in the config file:

_ListenAddress local_IP_of_the_node_\
_AllowUsers <[]()name-user[]()>@local_IP_of_the_machine_connecting_to_the_node_

where: 

_local_IP_of_the_node_ is the IP address of the RPI3 running the node as defined by the router (in the example below here it is 10.0.0.5)

local_IP_of_the_machine_connecting_to_the_node_ is the IP address of the computer that wants to connect to the RPI3 as defined by the router
***

F-10) Basic overview of the modem and router

In my case I have a DSL model connected to a router that provides access to internet for all my devices, computers, smartphone, etc. The following instructions may change for different models of DSL modems and routers. Only the general procedure is outlined here.

DSL modem
Access the DSL modem (usually with a web browser typing 192.168.1.1 or something like that, see the manual of the modem). The modem defines a private IP for the Raspberry PI or the router. The private IP address assigned by the modem to my router is 192.168.1.2. 

When there is also a router
On the web-browser type the IP address to access the web interface of the device. This is not the private IP assigned by the modem (in the above case, 192.168.1.2). See the manual of the router. In my case the router internal IP address is 10.0.0.1

In the router a static internal IP address should be set for the Raspberry PI, for example something like 10.0.0.5. In this way the RPI3 will always have the same local IP address. If no router is present, something similar should be done in the modem. Fixing the local IP address comes handy in many situations, for example when ssh is used to connect to the RPI3 from another machine within the local network.

***

F-11) Setup a static hostname when the RPI3 is connected to the internet via a dynamic IP address

This is only necessary when the RPI3 should be accessed using an ssh client from anywhere (with some precautions).

Various DNS name services are [available](https://help.ubuntu.com/community/DynamicDNS) (usually for free). I have registered a domain with https://www.dynu.com/,
something like <[]()mydomain>.dynu.net, where <[]()mydomain[]()> is the chosen name for the domain. To make it working download and install the service ddclient:

`dnf install ddclient `

then change directory:\
`cd /etc`

and edit the file ddclient.conf to include the following instructions (more info [here](https://www.dynu.com/DynamicDNS/IPUpdateClient/DDClient)):

_daemon=3600                                                                                        # Check every hour_\
_syslog=yes                                                                                        # Log update msgs to syslog_\
_mail=root                                                                                              # Mail all msgs to root_\
_mail-failure=root                                                              # Mail failed update msgs to root_\
_pid=/var/run/ddclient.pid                                                              # Record PID in file_\
_use=web, web=checkip.dynu.com/, web-skip='IP Address' # Get ip from server_\
_server=api.dynu.com                                                                          # IP update server_\
_protocol=dyndns2_\
_login=myusername            # the username to access your account at DYNU.NET_\
_password=YOUR-PASSWORD                                   # Password to access DYNU.NET_\
_<[]()MYDOMAIN[]()>.DYNU.NET_

(NOTE: different DNS services may require some tuning of the instructions above here)\
To make sure that ddclient will be updated regularly, type:

`crontab -e`

then add the following line:\
_45 04 * * * /usr/sbin/ddclient  --force_

with this instruction an update will be performed daily at 04:45. \
Start and enable the service on boot by typing:

`systemctl start ddclient`\
`systemctl enable ddclient`

to get info about the status of the service:

`ddclient -daemon -debug -verbose -noquiet`


***

F-12) Configure the hosts file

The hosts file that is stored in the folder /etc should have at least the following lines:

_127.0.0.1                    <[]()localhost[]()>.<[]()localdomain[]()> localhost_\
_::1             localhost6.localdomain6 localhost6_\
_<[]()IP[]()>                                      <[]()local-name[]()>.<[]()hostname[]()> <[]()local-name[]()>_

where:

_<[]()IP[]()>_ -> is the ip address assigned or defined by the router for the RPI3 within the local network (in the example above here it is 10.0.0.5).

_<[]()localname[]()>_ -> is the name given to the Raspberry PI with the command hostnamectl at the beginning of the installation.

_<[]()hostname[]()>_ -> is the name registered with the DNS service (e.g. if the domain is _<[]()mydomain[]()>.dynu.net_  then _<[]()hostname[]()>_ is equal to _<[]()mydomain[]()>_).


***

F-13) Access remotely the Raspberry PI using a ssh client

For windows OS computers, for example use the program [*Putty*](https://www.chiark.greenend.org.uk/~sgtatham/putty/) or [*Bitwise ssh client*](https://www.bitvise.com/ssh-client) (some info [here](https://www.server-world.info/en/note?os=Fedora_25&p=ssh)).

Using the SSH client program, the input for the server host should be: <[]()mydomain[]()>.dynu.net\
and for the port: 19899

At the input request for the "username", the name of the <[]()user[]()> that was defined during the initial installation of Fedora on the RP3 should be provided, then input the relative password.
(NOTE: the computer used to access the RPI3 should not be on the same internet line of the server, unless the access is defined through the local network, see discussion few steps above here)


***

F-14) [Access the Raspberry PI using Key-Based authentication instead of password-based login](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/deployment_guide/s2-ssh-configuration-keypairs)


A RSA key pair should be created using Putty or Bitwise ssh client on your windows machine (not the Raspberry PI server). For example with Bitwise ssh client click on _client key manager_ then choose _generate new_. Once the key is created click on _export_ to export the public key that will be named: _authorized_keys_.

Use the sftp option of the ssh client program to transfer the file authorized_keys in the folder /home/<[]()user[]()>/.ssh.\
(NOTE: <[]()user[]()> is the name of user that has access to the Raspberry PI)\
(NOTE2: if the folder /home/<[]()user[]()>/.ssh does not exist it must be created by typing on the Raspberry PI machine as a user (not administrator/root): `mkdir /home/<user>/.ssh`)

Change some permission rules by typing:

`chmod 0700 /home/<user>/.ssh`\
`chmod 0600 /home/<user>/.ssh/authorized_keys`

Finally modify the _sshd_config_ file in /etc/ssh by replacing:

_PasswordAuthentication yes_\
with:\
_PasswordAuthentication no_

Now to access remotely the RPI3 the public/private keys and the password are both required, that means that the public key has to be present on the machine that is trying to access the RPI3.

***

F-15) Little extra protection against possible brute force attacks

Download and install [fail2ban](https://fedoraproject.org/wiki/Fail2ban_with_FirewallD):

`dnf install fail2ban`

copy the file _jail.conf_ in _jail.local_:

`cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`

If needed, the configuration file _jail.local_ can be modified. With new updates of fail2ban, the local file won't be deleted. The default configuration seems ok to me and so far I made no changes.\
Finally enable the service on boot:\
`systemctl enable fail2ban`


***

F-16) Additional Fedora packages that need to be installed:

`dnf install git wget patch m4 bzip2 unzip tar libsodium-devel gcc gcc-c++ leveldb-devel make snappy-devel ntfs-3g gpm`

the package _gpm_ will enable the use of the mouse on a text-based screen (no GUI), it is very handy and very old school!

`systemctl enable gpm`

***

F-17) Enable sudo 

As a root (superuser) type:

`usermod <user> -a -G wheel`

where <[]()user[]()> is the name of the user that has access to the RPI3 (<[]()user[]()> is the name assigned during the initial Fedora installation). To activate the change, log out and log in again with the <[]()user[]()> name.      
Note: the use of the sudo command is potentially dangerous because someone that acquires the <[]()user[]()> password has automatically complete access to the system.

***

F-18) Enable zram

zram is a very useful application that essentially compresses into the physical ram data that would be stored in the swap memory. It is extremely efficient and fast compared to swap memory.
To enable the service and create a small footprint zram swap with size 120MB, as root/superuser, edit the file _zram.service_ located in /usr/lib/systemd/system and make sure the following lines are included:

   _[Unit]_\
   _Description=Service enabling compressing RAM with zRam_\
   _ConditionKernelCommandLine=!inst.zram=off_\
   _ConditionKernelCommandLine=!inst.zram=0_

   _[Service]_\
   _Type=oneshot_\
   _ExecStartPre=/usr/bin/bash -c "modprobe zram"_\
   _ExecStartPre=/usr/bin/bash -c "echo 126005248 > /sys/block/zram0/disksize"_\
   _ExecStart=/usr/libexec/anaconda/zramswapon_\
   _ExecStop=/usr/libexec/anaconda/zramswapoff_\
   _RemainAfterExit=yes_

To enable and start the service:\
`systemctl enable zram`\
`systemctl start zram`

To disable the physical swap, simply edit the file /etc/fstab and comment the line that
mount it. Just add # at the beginning of the line that looks like this:

_# UUID=a3249530-b6cd-41a4-b213-f85856a7ccb0 swap                    swap    defaults        0 0_

and reboot the RPI3. 
To see the change type:\
`free -m`

the output is something like this:\
_&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;total&nbsp;&nbsp;&nbsp;&nbsp;used&nbsp;&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;&nbsp;&nbsp;shared&nbsp;&nbsp;&nbsp;&nbsp;buff/cache&nbsp;&nbsp;&nbsp;&nbsp;available_\
_Mem:&nbsp;&nbsp;&nbsp;&nbsp;960&nbsp;&nbsp;&nbsp;&nbsp;372&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;574&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;572_\
_Swap:&nbsp;&nbsp;&nbsp;&nbsp;120&nbsp;&nbsp;&nbsp;&nbsp;23&nbsp;&nbsp;&nbsp;&nbsp;97_

The original swap memory (~500MB) was removed, now the total swap define by zram is _total: 120M_. 
To monitor the zram usage while a program is running, as a root/administrator type `cat /proc/swaps`.

NOTE: Running Tezos takes on average ~90M of swap space. However compiling Tezos requires a larger amount of swap memory.
The physical swap on the sd card should be temporarily re-enabled. A better permanent solution is to create a swap file on an external SSD (see [page [f]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit-and-create-a-swap-file-on-a-SSD)).

To enable a better compression algorithm (lz4), add the following lines to the file zram.service (before the line starting with _ExecStart=..._):

_ExecStartPre=/usr/bin/bash -c "modprobe zram"_\
_ExecStartPre=/usr/bin/bash -c "echo lz4 > /sys/block/zram0/comp_algorithm"_

Then enable the service with `systemctl enable zram`, or if the service was already activated use the command `systemctl daemon-reload`. The new compression algorithm lz4 should be added to the kernel following the instructions in the next step. To verify that the new algorithm is in place, type `cat /sys/block/zram0/comp_algorithm`.


***

F-19) Enable zswap

zswap compresses the data in the cache and performs other operations when a large amount of data needs to be accessed by a program. Some info and comparison between zram and zswap [here](https://askubuntu.com/questions/471912/zram-vs-zswap-vs-zcache-ultimate-guide-when-to-use-which-one) and [here](https://unix.stackexchange.com/questions/406925/prevent-zram-lru-inversion-with-zswap-and-max-pool-percent-100).

It is unclear at the moment whether zram is better than zswap or both should be both activated before running Tezos. 

With Fedora zswap is already available and it needs to be enabled permanently on boot. As a root/superuser edit the file _/etc/default/grub_ and make sure the following line is included:

_GRUB_CMDLINE_LINUX="zswap.enabled=1 zswap.max_pool_percent=20 zswap.compressor=lz4"_

The default compression ratio defined by the label _zbud_ is 2:1. To increase the compression to 3:1 the label _z3fold_ should be used by simply adding to _GRUB\_CMDLINE\_LINUX_ the following instruction: _zswap.zpool=z3fold_ within the " " space.\
To activate the new configuration type the following command:\
`grub2-mkconfig -o /boot/efi/EFI/fedora/grub.cfg`

The best use of zswap is in combination with the compression algorithm lz4, which needs to be made available to the kernel. Create a new file _/etc/dracut.conf.d/lz4.conf_ with the following line:

_add_drivers+="lz4 lz4_compress"_

then type the command:\
`dracut --regenerate-all --force`

It takes few minutes to be completed. After rebooting the machine, zswap is ready. The parameter used by zswap are stored in _/sys/module/zswap/parameters_. \
To find out if zswap is enabled type:\
`cat /sys/module/zswap/parameters/enabled`\
the output should be: _Y_.

And to make sure that lz4 is the compressor, type:\
`dmesg | grep -i zswap`\
the last line of the output should be: _[    4.303601] zswap: loaded using pool lz4/zbud_

To monitor the usage of zswap while a program with large cache requirement is runnnig, type:\
`grep -R . /sys/kernel/debug/zswap/`





***

F-20) Increase the limit of the number of open files

Tezos may need to open a large number of files, the default limit for a single application and in general for a user is rather small (I think 999). To increase the number of files, as root/superuser edit the file _limits.conf_ in /etc/security and add the following lines at the end of the file (before the line "# End of file"):

_<[]()user[]()>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;soft&nbsp;&nbsp;&nbsp;&nbsp;nofile&nbsp;&nbsp;&nbsp;&nbsp;9999_\
_<[]()user[]()>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;hard&nbsp;&nbsp;&nbsp;&nbsp;nofile&nbsp;&nbsp;&nbsp;&nbsp;10000_

where as usual _<[]()user[]()>_ is the name of the user of the account. To find out the max number of allowed open files:\
`ulimit -Hn`\
`ulimit -Sn`


or for a general overview\
`ulimit -a`

To see the current number of open files:\
`lsof -u <user> |wc -l`

***

F-21) Modify kernel parameters.

To optimize the RPI3 when running tezos certain parameters in the kernel configuration should be changed. The following values are based on several running tests on the zeronet (still under revision on the mainnet Aug/25). As root/superuser open the file _sysctl.conf_ in the folder /etc and add the following lines:

_# these are the original values (for reference)_\
_#_\
_# net.ipv4.tcp_tw_reuse = 0_\
_# kernel.keys.persistent_keyring_expiry = 259200_\
_# net.ipv4.ip_local_port_range = 32768    60999_\
_# net.ipv4.tcp_fin_timeout = 60_\
_# net.ipv4.tcp_keepalive_intvl = 75_\
_# net.ipv4.tcp_keepalive_probes = 9_\
_# net.ipv4.tcp_keepalive_time = 7200_\
_# net.netfilter.nf_conntrack_tcp_timeout_established = 432000_\
_# net.netfilter.nf_conntrack_generic_timeout = 600_\
_# net.netfilter.nf_conntrack_tcp_timeout_fin_wait = 120_\
_#_\
_# vm.vfs_cache_pressure = 100_\
_# vm.dirty_ratio = 20_\
_# vm.dirty_background_ratio = 10_\
_# vm.dirty_expire_centisecs = 3000_\
_# vm.dirty_writeback_centisecs = 500_\
_#vm.min_free_kbytes = 3798_\
_#_

_net.ipv4.tcp_tw_reuse = 1_\
_kernel.keys.persistent_keyring_expiry = 459200_\
_net.ipv4.ip_local_port_range = 18000    60999_\
_net.ipv4.tcp_fin_timeout = 15_\
_net.ipv4.tcp_keepalive_intvl = 604800_\
_net.ipv4.tcp_keepalive_probes = 20_\
_net.ipv4.tcp_keepalive_time = 604800_\
_net.netfilter.nf_conntrack_tcp_timeout_established = 1814400_\
_net.netfilter.nf_conntrack_generic_timeout = 600_\
_net.netfilter.nf_conntrack_tcp_timeout_fin_wait = 15_

_vm.vfs_cache_pressure = 200_\
_vm.dirty_ratio = 5_\
_vm.dirty_background_ratio = 2_\
_vm.dirty_expire_centisecs = 100_\
_vm.dirty_writeback_centisecs = 100_\
_vm.min_free_kbytes = 8192_

To activate the changes, type:\
`sysctl -p`

the current kernel configuration can be explored with this command:\
`sysctl -a|more`

***

F-22) Modify the tezos file _config.json_ located in ./.tezos-node

These are some of configuration parameters that I found helping to run Tezos better on the RPI3 (still under revision Aug/25). As a user, just create a _config.json_ file and add the following:

_{_\
_&nbsp;&nbsp;&nbsp;"rpc": {_\
_&nbsp;&nbsp;&nbsp;"listen-addr": "localhost:8733",_\
_&nbsp;&nbsp;},_\
_&nbsp;&nbsp;"p2p": {_\
_&nbsp;&nbsp;&nbsp;"bootstrap-peers": [_\
_&nbsp;&nbsp;&nbsp;"boot.tzbeta.net",_\
_&nbsp;&nbsp;&nbsp;"localhost:7733"_\
_&nbsp;&nbsp;&nbsp;],_\
_&nbsp;&nbsp;&nbsp;"listen-addr": "localhost:9733",_\
_&nbsp;&nbsp;&nbsp;"limits":{_\
_&nbsp;&nbsp;&nbsp;"connection-timeout":20,_\
_&nbsp;&nbsp;&nbsp;"authentication-timeout":15,_\
_&nbsp;&nbsp;&nbsp;"max-connections":20,_\
_&nbsp;&nbsp;&nbsp;"expected-connections": 20,_\
_&nbsp;&nbsp;&nbsp;"max-incoming-connections": 0,_\
_&nbsp;&nbsp;&nbsp;"backlog": 0,_\
_&nbsp;&nbsp;&nbsp;"read-buffer-size":4096,_\
_&nbsp;&nbsp;&nbsp;"read-queue-size":256,_\
_&nbsp;&nbsp;&nbsp;"write-queue-size":256,_\
_&nbsp;&nbsp;&nbsp;"swap-linger":60,_\
_&nbsp;&nbsp;&nbsp;"known_points_history_size":200,_\
_&nbsp;&nbsp;&nbsp;"known_peer_ids_history_size":200,_\
_&nbsp;&nbsp;&nbsp;"max_known_points":[200,100],_\
_&nbsp;&nbsp;&nbsp;"max_known_peer_ids":[200,100]}_\
_&nbsp;&nbsp;},_\
_&nbsp;&nbsp;&nbsp;"shell":{_\
_&nbsp;&nbsp;&nbsp;"chain_validator":{"bootstrap_threshold":4}}_\
_&nbsp;&nbsp;}_

Note that the non-default ports (7733, 8733, 9733) should be revised according to the port numbers defined by the owner of the RPI3.\
_"boot.tzbeta.net"_ should be used on the mainnet, on the zeronet instead the line should be replaced by this: _"bootzero.tzalpha.net"_ 

***
F-23) Reducing Disk I/O

As a root, edit the file _/etc/fstab_ and add the flag _noatime_ to the line similar to this one:

_UUID=9a926ac9-5938-4539-bb79-72f87b36095f &nbsp;&nbsp; / &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ext4 &nbsp;&nbsp; defaults  1 1_

basically it should look like this:

_UUID=9a926ac9-5938-4539-bb79-72f87b36095f &nbsp;&nbsp; / &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ext4 &nbsp;&nbsp; defaults,noatime  1 1_

***

F-24) Inquire the Tezos network from a remote machine on a local network

It is very convenient to be able to perform certain operations using the tezos-client program from a remote machine different than the one running the tezos node. Security can be increased for example when the remote machine is only
connected to a local network while completely off the internet. 
The remote machine not running the node must have all the Tezos programs installed.
In the machine running the node, the file _config.json_ should be modified by replacing:

_&nbsp;&nbsp;&nbsp;"listen-addr": "localhost:8733",_

with something like this:

_&nbsp;&nbsp;&nbsp;"listen-addr": "192.168.0.5:8733",_

where it is assumed that _192.168.0.5_ is the local ip address of the running node. To find out this ip address, type `ip a`. Now the remote machine can inquire the network by tapping into the running node. A simple test would be to type the following command on the remote machine:

`/home/<user>/tezos/tezos-client -addr 192.168.0.5 -port 8733 rpc get /chains/main/blocks/head/helpers/current_level`

Note: a port must be opened through the firewall on the machine running the node (e.g. `firewall-cmd --permanent --zone=public --add-port=8733/tcp`, then to apply the change restart the firewall with `systemctl restart firewalld`)
***

F-25) Use of the Tezos signer (locally and remotely)

The main advantage of using the Tezos signer is that the password of the secret key needs to be provided only at the start of tezos-signer program. The tezos-baker and tezos-endorser can be restarted as needed (see next section) while the tezos-signer keeps running. To launch the tezos-signer on the same machine running the node:

`./tezos-signer -d /home/<user>/.tezos-signer launch socket signer -p 9793 -M 0x01,0x02`

The socket tpc communication uses the localhost (127.0.0.1) address and a port arbitrarily set to 9793. The location of the original keys is specified by
the flag _-d /home/<[]()user[]()>/.tezos-signer_. Important: make sure the original key files are in the subfolder _.tezos-signer_ before moving to the next step. The flag _-M 0x01,0x02_ allows the program to sign only baking and endorsing operations (no transactions). The following command will import in the default location (_/home/<[]()user[]()>/.tezos-client_) the secret key in a "special format":

`./tezos-client -d /home/<user>/.tezos-signer import secret key <alias_baking_account> tcp://localhost:9793/<address_baking_account> -f`

See [page s-2](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-2%5D-Learn-how-to-use-the-tezos-signer-program-with-a-tcp-port-or-a-unix-socket) for more details about these commands. 

To launch for example the baker program, just type:

`./tezos-baker-004-Pt24m4xi -port 8733 -R tcp://localhost:9793/<address_baking_account> run with local node /<some_location>/.tezos-node <alias_baking_account>`

and similar for the endorser program. The non-default port 8733 is used for the rpc communication and the tezos data are stored in a non-default _<[]()some_location[]()>_ (both to be set in the _config.json_ file).

+++++++++++++++++++++++++++++++++++++++++

If the tezos-signer is launched from a remote machine not running a tezos node, the command is similar to the one above here but the address of the remote machine needs to be specified:

`./tezos-signer -d /home/<user>/.tezos-signer launch socket signer -a 192.168.0.9 -p 9793 -M 0x01,0x02`

where it is assumed that the IP address of the remote machine within the local network is 192.168.0.9\
The firewall should allow the communication between machines through the designated port 9793, on Fedora the following command will do the job:

`firewall-cmd --permanent --zone=public --add-port=9793/tcp`

The remote machine can be isolated from the internet by editing the ethernet interface file _ifcfg-eth0_ which in Fedora is located here _/etc/sysconfig/network-scripts_. Make a copy of the file first, then replace the line:
 
_BOOTPROTO=dhcp_\
with

_BOOTPROTO=static_\
_IPADDR=192.168.0.9_\
_NETMASK=255.255.255.0_\
_BROADCAST=192.168.0.255_

then restart the network (`nmcli con load /etc/sysconfig/network-scripts/ifcfg-eth0` and `nmcli con up eth0`) or reboot the machine.\
The local network IP address of the machines is assigned by the local router or modem. This address can be reserved, for example the local IP address of the tezos-signer machine will always be 192.168.0.9. One would need to enter the configuration page of the router or modem and assign a unique IP address to a particular machine identified by the MAC address of the ethernet card on that machine. The specific instructions for the task depends on the router model.

On the machine running the node all the commands described earlier to import the secret key and launch the baking and endorsing programs should be modified to include the correct IP address of the tezos-signer by replacing _tcp://localhost:9793_ with _tcp://192.168.0.9:9793_


***

F-26) Automatic restart of the node, baking and endorsing programs with a crontab script

Why restart? With time the amount of free ram memory available for cache decreases. A restart will reset the ram freeing the used memory.
The following script _tz-restart.sh_ is called every 2 days at 1am, it will stop and start again the tezos programs. As a user type:

`crontab -e`

and add the following line:

_0 1 */2 * * /home/<[]()user[]()>/tz-restart.sh_

where  _/home/<[]()user[]()>_ is the location of the script. The script should have permission to be executed (`chmod 775 _tz-restart.sh_`) and should look something like this:

_#! /bin/bash_

_sleep 10_\
_kill -2 $(pgrep -f tezos-baker-004-Pt24m4xi)_\
_sleep 10_\
_kill -2 $(pgrep -f tezos-endorser-004-Pt24m4xi)_\
_sleep 20_\
_kill -2 $(pgrep -f tezos-node)_\
_sleep 60_\
_sync ; echo 3 | sudo tee -a /proc/sys/vm/drop_caches_

_D=$(ls /tmp/.X11-unix |tr 'X' ':')_\
_sleep 20_\
_DISPLAY=$D xterm -geometry 168x40+902+450 -hold -e bash -c "/home/<[]()user[]()>/tezos/tezos-node run"&_\
_sleep 120_\
_DISPLAY=$D xterm -geometry 120x40+0+0 -hold -e bash -c "/home/<[]()user[]()>/tezos/tezos-baker-004-Pt24m4xi -port 8733 -R tcp://localhost:9793/<[]()address_baking_account[]()> run with local node /<some_location>/.tezos-node <[]()alias_baking_account[]()>"&_\
_sleep 30_\
_DISPLAY=$D xterm -geometry 120x40+0+470 -hold -e bash -c "/home/tzuser/tezos/tezos-endorser-004-Pt24m4xi -port 8733 -R tcp://localhost:9793/<[]()address_baking_account[]()> run <[]()alias_baking_account[]()>"&_\
_sleep 10_

The _sleep_ statements gives the RPI3 some time to complete the various tasks before starting a new one.\
Replace _tcp://localhost:9793/_ with _tcp://192.168.0.9:9793/_ if the tezos-signer is located on a different machine, for example one with IP address 192.168.0.9.\
In the script the line "D=$(ls /tmp/.X11-unix |tr 'X' ':')" defines the display number that is used by the GUI.
If the _sudo_ command is disabled (as it should) make sure that the following lines are included in the sudoers file, as root type `visudo` and add at the end of the file:

_<[]()user[]()> ALL=(root) !ALL_\
_<[]()user[]()> ALL=(root) NOPASSWD:/bin/tee_

The automatic restart is very practical but only in combination with the tezos-signer, even running on a local machine, because the baker and endorser programs do not need the password to operate since the tezos-signer is handling the signing and it does not need a restart.\
A problem may arise if the timing of the automatic restart operation overlap with a baking or endorsing slot. The above
script should be modified to 1) probe for the current blockchain head number,  2) assess the proximity of incoming baking and endorsing 3) eventually delay the restart. This modified script can be found on [page [d]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bd%5D-Bash-script-to-automatically-restart-Tezos-programs-wisely).

***

F-27) Final remarks

Keep the Fedora packages updated regularly:

`dnf upgrade`

and update the firware with:

`rpi-firmware-update`

To turn off the Raspberry PI, type as a superuser:

`halt`

And to reboot the Raspberry PI:

`shutdown -r now`


***
The instructions to install Opam, OCaml and Tezos can be found on [page [c]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-mainnet-and-zeronet-(revised-11-24-18)).

To run Tezos on the mainnet the blockchain data MUST be store on an external USB storage unit. See the [update page [g]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bg%5D-Updates) for some info and [page [f]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit) to setup the external storage unit. 
***

