
Please Note: The following steps are revised notes that includes only the setup of the OS. The OLD original instructions are available [here](https://stackedit.io/viewer#!provider=gist&gistId=de093464b378455ed9a32958f4c57364&filename=RaspberryPI-Tezos.md)

***

### **Step by step setup of a Raspberry Pi 3 with Fedora OS (instructions to install Opam, OCaml and Tezos on a different page)**

The following instructions will prepare a Raspberry PI 3 Model B to run a Tezos node. The main features are:

- no desktop environment like Gnome or KDE, just basic X windows (X11) to allow for opening multiple terminals on the screen.\
- only ssh server will be available to access the machine remotely through a non-standard port, firewall enabled.\
- setup of the DNS service and a domain for the Raspberry PI when the ISP assigns only a dynamic IP address for internet access.\

(use of ssh is not recommended for security reasons. In cans the steps involving the setup of the ssh service can be skipped).

I try to provide detailed instructions (mainly on "how" rather than "why" of the various commands) assuming minimal knowledge of the subjects. Time to complete the project may vary depending on experience. Links to additional info are posted along the way. For further details and/or for better understanding of the various commands, web-browsing of the internet is the best option.
There is only one specific requirement before starting, that is to have some familiarity with a command-line based text editor for linux (some editors [here](https://www.tecmint.com/best-open-source-linux-text-editors/)). My editor of choice is Vi mainly because it is preinstalled in all linux distributions ([quick tutorial](https://www.tutorialspoint.com/unix/unix-vi-editor.htm)). 
I assume all this is in hand:

    Raspberry Pi 3 Model B+
    usb mouse and keyboard
    monitor with HDMI port 
    Raspberry Pi Power Supply 5V 3A (Micro USB) 
    LAN internet connection to a internet modem/router
    Micro SD card (some options [here](http://www.pidramble.com/wiki/benchmarks/microsd-cards))
    The one I have is a Samsung MB-MC32GA/EU 32GB EVO Plus Micro SD UHS-I Card (speed up to 95MB/s).

Similar steps can be applied using a different OS (e.g. Raspbian, Ubuntu, etc), the commands and the name of the packages may be slightly different.
—————————————————————————————————

F-1) Download fedora ARM servers minimal instructions [here](https://arm.fedoraproject.org/)
Write an image on the SD card using Etcher instructions [here](https://etcher.io/)

Install the SD card in the Raspberry Pi and power on. During the first boot the following steps should be executed:
1. setup the password for the root (also called superuser or administrator) 
2. create at least one user that will have access to the Raspberry PI
3. setup time zone

NOTE: unless explicitly mentioned, all the following commands, steps F-1) through F-15) should be typed as root (superuser). 
The first login should be as a user then to login as a root (superuser, administrator) type:

$ su

followed by the root password. 
(NOTE: I do not particularly like the use of the [`sudo` command](https://www.sudo.ws/intro.html))


—————————————————————————————————

F-2) [Enlarge the root partition](https://fedoraproject.org/wiki/Architectures/ARM/F26/Installation)

To expand Fedora over the entire available space of the SD card, type as a root:

$ df -h

$ growpart /dev/mmcblk0 4

$ resize2fs /dev/mmcblk0p4

$ df -h

—————————————————————————————————

F-3) List of active services ([link1](https://docs-old.fedoraproject.org/en-US/Fedora/18/html/System_Administrators_Guide/s1-services-running.html), [link2](https://fedoraproject.org/wiki/Systemd))

To get an overview of what is running on Fedora, type:

$ systemctl list-units --type=service

—————————————————————————————————

F-4) Define the local name of the machine

Type:

$ hostnamectl set-hostname <[]()name-of-the-machine[]()>

$ hostnamectl status

where <[]()name-of-the-machine[]()> is the name you have chosen for the Raspberry PI.

—————————————————————————————————

F-5) Installation and minimal setup of X11 (X windows) ([link1](https://ask.fedoraproject.org/en/question/92176/how-to-install-and-start-x-on-a-fedora-minimal-installation/), [link2](http://blog.mclaughlinsoftware.com/2015/06/09/fedora-x11-install/), [link3](https://itservices.usc.edu/unix/xwin/xwincustom/))

This will provide the environment to open multiple terminal shells. First download and install some packages:

$ dnf groupinstall base-x

$ dnf install twm

$ dnf install xorg-x11-apps

then change the directory:

$ cd /etc/x11

To list the content of the folder type:

$ ls

or alternatively: 

$ ls -l

With the editor of choice open the file Xresources and at the end of the file add the following text to configure a bit the terminal shells in X windows (NOTE: to use the vi editor just type vi Xresources):

xterm*vt100*Geometry: 120x40+0+0\
xterm*Background: black\
xterm*Foreground: white\
xterm*Savelines: 2000

To start X windows type as a user (not root):

$ startx

(NOTE: to copy and paste text in X windows: copy-> highlight the text holding the left button of the mouse, paste-> press the central button of the mouse, text will be passed at the location of the cursor).

—————————————————————————————————

F-6) Install few more packages ([link1](https://fedoraproject.org/wiki/Networking/CLI), [link2](https://docs-old.fedoraproject.org/en-US/Fedora/11/html/Security_Guide/sect-Security_Guide-Server_Security-Verifying_Which_Ports_Are_Listening.html), [link3](https://hackertarget.com/nmap-cheatsheet-a-quick-reference-guide/))

Type:

$ dnf install nmap

$ dnf install policycoreutils-python-utils

check the status of the network and disable the wifi connection (for security reason):

$ nmcli general status

$ nmcli device status

$ nmcli radio wifi off

to look for open ports:

$ nmap -sT -O localhost

—————————————————————————————————

F-7) Get familiar with the firewall and change default access port number of the SSH server (22) to a different number (for example 19899) )** ([link1](https://fedoraproject.org/wiki/Firewalld?rd=FirewallD), [link2](http://linux.rofer.me/2016/12/changing-ssh-port-on-fedora-25.html))

For an overview:

$ firewall-cmd --list-all-zones

or type this to list the ports that are open in the zone called public:

$ firewall-cmd --zone=public --list-ports

To add a port to a specific zone (in this case port 19899 to the zone named public):

$ firewall-cmd --permanent --zone=public --add-port=19899/tcp

If needed, type the following to remove a port:

$ firewall-cmd --permanent --zone=public --remove-port=19899/tcp

Copy the file ssh.xml in the folder /etc/firewalld/services by typing:

$ cp /usr/lib/firewalld/services/ssh.xml  /etc/firewalld/services

change directory:

$ cd /etc/firewalld/services

open the file ssh.xml with the editor and replace in <[]()port protocol="tcp" port="22"/[]()> the port number 22 with 19899, then restart the service:

$ systemctl restart firewalld

—————————————————————————————————

F-8) [Add the new port for ssh to SELinux](https://fedoraproject.org/wiki/SELinux/semanage)


To add the new port:

$ semanage port -a -t ssh_port_t -p tcp 19899

If the port is already defined by default, replace -a with -m and type instead:

$ semanage port -m -t ssh_port_t -p tcp 19899

If needed, to delete the port:

semanage port -d -t ssh_port_t -p tcp 19899

and to check the status:

semanage port -l |grep ssh_port_t

or:

sestatus

If SElinux is causing troubles, edit the file selinux locate in /etc/sysconfig and replace _enabled_ with _disabled_. Restart the machine after the change.

—————————————————————————————————

F-9) [Changes in the configuration file of the service enabling the SSH server](https://www.server-world.info/en/note?os=Fedora_25&p=ssh)


In /etc/ssh use the editor to open the file sshd_config. The following lines should be present in the file:

port 19899\
passwordAuthentication yes\ 
(NOTE: set no for passwordAuthentication after authorized_keys is copied in /home/max/.ssh, see later)\
permitrootlogin no\
permitemptypassword no\
AllowUsers <[]()name-user[]()>\
(NOTE: <[]()name-user[]()> is the name of the user that was created during the first installation) \
pubkeyauthentication yes\
challengeresponseauthentication no

Restart the service:

systemctl restart sshd

—————————————————————————————————

F-10) Basic general instructions to open ports on the modem and router

In my case I have a DSL model connected to a router that provides access to internet for all my devices, computers, smartphone, etc. The following instructions may change for different models of DSL modems and routers. Only the general procedure is outlined here.

DSL modem
Access the DSL modem (usually with a web browser typing 192.168.1.1 or something like that, see the manual of the modem). The modem defines a private IP for the Raspberry PI or the router. The private IP address assigned by the modem to my router is 192.168.1.2. Find the option port forwarding and setup the internal/external port to 19899 (protocol TCP) for the specific IP address associated to the router or the Raspberry PI (if it is directly connected to the DSL modem).

When there is also a router
On the web-browser type the IP address to access the web interface of the device. This is not the private IP assigned by the modem (in the above case, 192.168.1.2). See the manual of the router. In my case the router internal IP address is 10.0.0.1

In the router a static internal IP address should be set for the Raspberry PI, for example something like 10.0.0.5.  If no router is present the same should be done instead in the modem. Find the port forwarding option and for the machine with IP 10.0.0.5 open the public/private port 19899.

—————————————————————————————————

F-11) Setup a static hostname when the Raspberry PI is connected to the internet via a dynamic IP address

Various DNS name services are [available](https://help.ubuntu.com/community/DynamicDNS) (usually for free). I have registered a domain with https://www.dynu.com/,
something like <[]()mydomain>.dynu.net, where <[]()mydomain[]()> is the chosen name for the domain. In this way the Raspberry Pi can be accessed using an ssh client from anywhere. To make it working download and install the service ddclient:

dnf install ddclient 

then change directory:

cd /etc

and edit the file ddclient.conf to include the following instructions (more info [here](https://www.dynu.com/DynamicDNS/IPUpdateClient/DDClient)):

daemon=3600                                                                                        # Check every hour\
syslog=yes                                                                                        # Log update msgs to syslog\
mail=root                                                                                              # Mail all msgs to root\
mail-failure=root                                                              # Mail failed update msgs to root\
pid=/var/run/ddclient.pid                                                              # Record PID in file\
use=web, web=checkip.dynu.com/, web-skip='IP Address' # Get ip from server\
server=api.dynu.com                                                                          # IP update server\
protocol=dyndns2\
login=myusername            # the username to access your account at DYNU.NET\
password=YOUR-PASSWORD                                   # Password to access DYNU.NET\
<[]()MYDOMAIN[]()>.DYNU.NET

(NOTE: different DNS services may require some tuning of the instructions above here)\
To make sure that ddclient will be updated regularly, type:

crontab -e 

then add the line:\
45 04 * * * /usr/sbin/ddclient  --force

with this instruction an update will be performed daily at 04:45. \
Start and enable the service on boot by typing:

systemctl start ddclient

systemctl enable ddclient

to check how it is working:

ddclient -daemon -debug -verbose -noquiet

—————————————————————————————————

F-12) Configure the hosts file

The hosts file that is stored in the folder /etc should have at least the following lines:
127.0.0.1                    <[]()localhost[]()>.<[]()localdomain[]()> localhost\
<[]()IP[]()>                                      <[]()local-name[]()>.<[]()hostname[]()> <[]()local-name[]()>

where:
<[]()IP[]()> -> is the ip address assigned or defined by the router.\
<[]()localname[]()> -> is the name given to the Raspberry PI with the command hostnamectl at the beginning of the installation.\
<[]()hostname[]()> -> is the name registered with the DNS service (e.g. if the domain is <[]()mydomain[]()>.dynu.net  then <[]()hostname[]()> is equal to <[]()mydomain[]()>).

—————————————————————————————————

F-13) Access remotely the Raspberry PI using a ssh client

For windows OS computers, for example use the program [*Putty*](https://www.chiark.greenend.org.uk/~sgtatham/putty/) or [*Bitwise ssh client*](https://www.bitvise.com/ssh-client) (some info [here](https://www.server-world.info/en/note?os=Fedora_25&p=ssh)).

Using the SSH client program, the input for the server host should be:
<[]()mydomain[]()>.dynu.net\
and for the port:\
19899

At the input request for the username provides the name of the user that was defined during the initial installation of Fedora on the Raspberry PI and then input the relative password.
(NOTE: the computer used to access the Raspberry PI server should not be on the same internet line of the server, basically it should have access internet from a different IP address)

—————————————————————————————————

F-14) [Access the Raspberry PI using Key-Based authentication instead of password-based login](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/deployment_guide/s2-ssh-configuration-keypairs)


A RSA key pair should be created using Putty or Bitwise ssh client on your windows machine (not the Raspberry PI server). For example with Bitwise ssh client click on client key manager then generate new. Once it is created click on export to export the public key that will be named authorized_keys.

Use the sftp option of the ssh client program to transfer the file authorized_keys in the folder /home/<[]()user[]()>/.ssh.\
(NOTE: <[]()user[]()> is the name of user that has access to the Raspberry PI)\
(NOTE2: if the folder /home/<[]()user[]()>/.ssh does not exist it must be created by typing on the Raspberry PI machine as a user (not administrator/root): mkdir /home/<[]()user[]()>/.ssh)

Change some permission rules by typing:

chmod 0700 /home/<[]()user[]()>/.ssh

chmod 0600 /home/<[]()user[]()>/.ssh/authorized_keys

Finally modify the sshd_config file in /etc/ssh by replacing:

PasswordAuthentication yes\
with:\
PasswordAuthentication no

Now to access remotely the Raspberry PI no password will be require if the login is made from the same machine where the RSA key pair was generated.

—————————————————————————————————

F-15) Little extra protection against possible intrusions

Download and install [fail2ban](https://fedoraproject.org/wiki/Fail2ban_with_FirewallD):

dnf install fail2ban

copy the file jail.conf in jail.local:

cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

If needed, the configuration file jail.local can be modified. With new updates of fail2ban, the local file won't be deleted. The default configuration seems ok to me and so far I made no changes.\
Finally enable the service on boot:

systemctl enable fail2ban

—————————————————————————————————

F-16) Additional Fedora packages that need to be installed:

dnf install git

dnf install wget

dnf install patch

dnf install m4

dnf install bzip2

dnf install unzip

dnf install tar

dnf install libsodium-devel

dnf install gcc

dnf install gcc-c++

dnf install leveldb-devel

dnf install make

dnf install snappy-devel

dnf install pkgconf-pkg-config

—————————————————————————————————

F-17) Enable sudo 

As a root (superuser) type:

usermod <[]()user[]()> -a -G wheel

where <[]()user[]()> is the name of the user that has access to the Raspberry PI (<[]()user[]()> is the name assigned during the initial Fedora installation. It will be invoked frequently further below). To activate the change, log out and log in again with the <[]()user[]()> name.

—————————————————————————————————

F-18) Open ports for Tezos

Assuming that the default ports for the network, RPC and peers search (9732, 8732, 7732) respectively will be changed to 9733(tcp), 8733(tcp and udc), 7733(udc), first open the ports in the modem and router following the procedure outlined earlier for the ssh service (in the previous example port 19899 was opened for ssh). Then type as a superuser:

firewall-cmd --permanent --zone=public --add-port=9733/tcp

firewall-cmd --permanent --zone=public --add-port=8733/tcp

firewall-cmd --permanent --zone=public --add-port=8733/udp

firewall-cmd --permanent --zone=public --add-port=7733/udp

systemctl restart firewalld

This may come handy if more than one machine is running Tezos using the same internet line.

—————————————————————————————————

F-19) Final remarks

Keep the Fedora packages updated regularly:

dnf upgrade

To turn off the Raspberry PI, type as a superuser:

halt

And to reboot the Raspberry PI:

shutdown -r now

—————————————————————————————————

Installation of Tezos and related stuff on a different page.\
—————————————————————————————————
