Here is a very easy option to run your own Tezos node on the betanet (or zeronet) almost effortlessly.

I made an image file containing a linux OS (Fedora 28) which is setup for running Tezos.
The main features are:

* minimal amount of services running or installed. 
* simple graphic interface (X11)
* only one account available (tzuser)
* unnecessary ports are closed, firewall up and ssh is disabled
* opam and OCaml already installed.
* kernel setup and tezos configuration (config.json) already tuned for minimal RAM usage
* restart of the node every 3 days is automatically enforced with crontab

The image file (RPI3-TEZOS-070218.img) is rather large ~7GB (sorry), it can be downloaded here:  
https://drive.google.com/file/d/1mxXyGeDHn5zitr7WLRjnBrPaB65nKZwd

Requirement:

    Raspberry Pi 3 Model B
    Micro SD card (at least 16GB)
    USB keyboard & mouse
    monitor with HDMI port
    LAN internet (no wireless), static or dynamic IP address
    optional but recommended (cooling fan and heatsinks)
    optional small UPS (<700 VA) for the router and RPI3. The tiny machine doesn't consume more that 5 W
    (there are also nice DIY projects to build your own UPS with Li-ion batteries)
    wish list a cool case with the Tezos logo

Write the image on a SD card using etcher (https://etcher.io) or a similar tool.\
Put the SD card in your RPI3 and boot the machine.  After the login (password: _tzuser_) 
a minimal graphic interface will start automatically.

The following commands should be typed only one time after the first boot of the RPI3.
In the text shell type the first command (mandatory):

`./resize.sh`

this is absolutely mandatory. It will inflate the OS to take the entire space on the SD card

***
Compilation of Tezos (betanet or zeronet) is very simple, although it takes some time (~1hr or so).
First get the latest copy of Tezos. As a user (not root/superuser) open a text shell and move to this folder _/home/tzuser_. Then for the betanet version type:

`git clone -b betanet https://gitlab.com/tezos/tezos.git`\
or the zeronet\
`git clone -b zeronet https://gitlab.com/tezos/tezos.git`

then move to the tezos folder with the command `mv tezos` and type:

`make build-deps`

this may take a while and at some point will ask for the tzuser password. Once completed the next two commands are:

`eval $(opam env)`\
followed by:\
`make`

***
Tezos is now compiled and ready to start.
If this is the first time a tezos node runs on the RPI3, the following command:

`./tz-init.sh`

will initialize the new node and will give it a unique identification fingerprint on the network (it takes several minutes).

Before starting the node, the following files need to replace the existing ones:   
**zeronet**\
`wget -NO /home/tzuser/tz-start.sh https://www.dropbox.com/s/eienap1sw6conzw/tz-start-zero.sh`  

`wget -NO /home/tzuser/tz-stop.sh https://www.dropbox.com/s/tjsx29xpb3qdd95/tz-stop-zero.sh`  

`wget -NO /home/tzuser/.tezos-node/config.json https://www.dropbox.com/s/ntjzokkkzsn70lc/config-zero.json`

**betanet**\
`wget -NO /home/tzuser/tz-start.sh https://www.dropbox.com/s/ozaqr0qdr3zuufl/tz-start-beta.sh`  

`wget -NO /home/tzuser/tz-stop.sh https://www.dropbox.com/s/lyotqxdqqe9rejn/tz-stop-beta.sh`  

`wget -NO /home/tzuser/.tezos-node/config.json https://www.dropbox.com/s/zc49v1w94cfx2k7/config-beta.json`

***
To start running the node simply type:

`./tz-start.sh`

This will open 4 text shells, one for the screen output of the _tezos-node_ program, the second one for the output of the _tezos-client_, the third and fourth shells are for _tezos-alpha-endorser_ and _tezos-alpha-baker_.

That's it. You have a functioning Tezos node. Note that there is a crontab script that will automatically restart the 4 programs every 3 days at 1am (not sure which time zone).

After few mins you'll see on one screen the node will start syncing and on the other screen a script like this: "Current Head: BLxxx" and then the script "bootstrapped".

To stop the Tezos node just type:

`./tz-stop.sh`

and to shutdown the RPI3:

`./tz-sleep.sh`

Additional commands, for example to create an identity or to transfer tezzies from an account
should follow the syntax described in the Tezos documentation (http://doc.tzalpha.net). Some info to store your xtz safely can be found in this wiki on page [0a].

***

If the Tezos program needs to be reinstalled (for example when there is a new version available or to switch from the zeronet to the betanet version), first remove the tezos folder:

`rm -rf /home/tzuser/tezos`

If this is not an upgrade but a switch from one version to another, the previous blockchain should be removed with:\
`rm /home/tzuser/.tezos-node/store/*`\
and\
`rm /home/tzuser/.tezos-node/context/*`\
as well as the identity of the node with:\
`rm /home/tzuser/.tezos-node/identity.json`

Then use the `git` command given above here to download the new version. The compilation should follow the previous procedure. If this a switch to a different version the command `./tz-init.sh` should be used again to initialize the new node. The usual commands apply to start/stop the node, `tz-start.sh` and `tz-stop.sh`.
***

I encourage to explore the system by opening additional text shells, in particular have a look at the
files that I modified, _config.json_ located in /home/tzuser/.tezos-node and the kernel configuration file _sysctl.config_ located in the folder /etc.
It is probably wise to update the OS from time to time, type:

sudo dnf upgrade (followed by the root password)

Password for user tzuser is: tzuser\
Password for root/superuser is: tothemoon

(no need to say that they should be changed)