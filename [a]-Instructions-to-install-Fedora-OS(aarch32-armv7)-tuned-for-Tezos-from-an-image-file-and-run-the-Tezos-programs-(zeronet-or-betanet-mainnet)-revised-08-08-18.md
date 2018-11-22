Here is a very easy option to run your own Tezos node on the betanet-mainnet (or zeronet) almost effortlessly.

I made an image file containing a linux OS (Fedora 28, aarch32/armv7) which is setup for running Tezos.
The main features are:

* minimal amount of services running or installed. 
* simple graphic interface (X11)
* only one account available (tzuser)
* unnecessary ports are closed, firewall up and ssh is disabled
* opam and OCaml already installed, however they need to be updated following the instructions on [page [c]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-betanet-mainnet-and-zeronet-(revised-11-22-18)).
* kernel setup and tezos configuration (config.json) already tuned for minimal RAM usage
* restart of the node every 3 days is automatically enforced with crontab (automatic restart not recommended anymore, but it is still possible)

The image file (RPI3-TEZOS-070218.img) is rather large ~7GB (sorry), it can be downloaded here:  
https://drive.google.com/file/d/1mxXyGeDHn5zitr7WLRjnBrPaB65nKZwd

Requirement:

    - Raspberry Pi 3 Model B (or B+)
    - Micro SD card (at least 16GB)
    - a second Micro SD card + USB card reader (at least 64GB) to store the blockchain data (alternatively a USB hard drive with external power supply). To run Tezos with RPI3 on the mainnet network this is absolutely necessary.
    - USB keyboard & mouse
    - monitor with HDMI port
    - LAN internet (no wireless), static or dynamic IP address
    - optional but recommended (cooling fan and heatsinks)
    - optional small UPS (<700 VA) for the router and RPI3. The tiny machine doesn't consume more that 5 W
    (there are also nice DIY projects to build your own UPS with Li-ion batteries)
    wish list a cool case with the Tezos logo

Write the image on a SD card using etcher (https://etcher.io) or a similar tool.\
Put the SD card in your RPI3 and boot the machine.  After the login (password: _tzuser_) 
a minimal graphic interface will start automatically.

The following commands should be typed only one time after the first boot of the RPI3.
In the text shell type the first command (mandatory):

`./resize.sh`

this is absolutely mandatory. It will inflate the OS to take the entire space on the SD card. It is the equivalent of the following commands: `growpart /dev/mmcblk0 4` and `resize2fs /dev/mmcblk0p4`.

***
Compilation of Tezos (betanet-mainnet or zeronet) is very simple, although it takes some time (~2hr or so).\
Please follow the instructions on [page [c]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-betanet-mainnet-and-zeronet-(revised-11-22-18)).

***
**Running Tezos programs (with or without the use of the image file RPI3-TEZOS-070218.img)**

After Tezos has been compiled, if this is the first time a tezos node runs on the RPI3, the following command, included in the image file will initialize the new node and will give it a unique identification fingerprint on the network (it takes several minutes):

`./tz-init.sh`

It is the equivalent of the command `./tezos-node identity generate 26.`

(OPTIONAL) Before starting the node, the following files need to replace the existing ones:   
**zeronet**\
`wget -NO /home/tzuser/tz-start.sh https://www.dropbox.com/s/eienap1sw6conzw/tz-start-zero.sh`  

`wget -NO /home/tzuser/tz-stop.sh https://www.dropbox.com/s/tjsx29xpb3qdd95/tz-stop-zero.sh`  

`wget -NO /home/tzuser/.tezos-node/config.json https://www.dropbox.com/s/ntjzokkkzsn70lc/config-zero.json`

**betanet-mainnet**\
`wget -NO /home/tzuser/tz-start.sh https://www.dropbox.com/s/ozaqr0qdr3zuufl/tz-start-beta.sh`  

`wget -NO /home/tzuser/tz-stop.sh https://www.dropbox.com/s/lyotqxdqqe9rejn/tz-stop-beta.sh`  

`wget -NO /home/tzuser/.tezos-node/config.json https://www.dropbox.com/s/zc49v1w94cfx2k7/config-beta.json`

***
The scripts _tz-start.sh_ included in the image file was originally used to start Tezos. It is no longer advised to do so. It is better to type the commands manually. However the script contains the necessary commands to manually start the programs and much more. To start running the node simply type in one text shell:\
`/home/tzuser/tezos/tezos-node run`

On another text shell type:\
`/home/tzuser/tezos/tezos-client bootstrapped`

and on two more text shells:\
_for the zeronet_\
`/home/tzuser/tezos/tezos-endorser-alpha run`\
`/home/tzuser/tezos/tezos-baker-alpha run with local node /home/tzuser/.tezos-node`

_for the betanet-mainnet_\
`/home/tzuser/tezos/tezos-endorser-002-PsYLVpVv run`\
`/home/tzuser/tezos/tezos-baker-002-PsYLVpVv run with local node /home/tzuser/.tezos-node`

That's it. You have a functioning Tezos node. 
After few mins you'll see on one screen the node will start syncing and on the other screen a script like this: "Current Head: BLxxx" and then the message "bootstrapped".

If the endorsement program fails with _Error: wrong predecessor_, it helps to add the flag `--endorsement-delay 5` at the end of the tezos endorser command, e.g. `/home/tzuser/tezos/tezos-endorser-002-PsYLVpVv run --endorsement-delay 5`. The number can be further reduced (I think the default is 10 seconds)

Note that in the image file RPI3-TEZOS-070218.img there is a crontab script that will automatically stop Tezos every 3 days and try to restart it using the script _tz-start.sh_ It is advised to disable crontab, just type `crontab -e` which will reveal two lines of instructions, simply add _#_ at the beginning of the two lines.


To stop the Tezos node and all the related programs just type:

`./tz-stop.sh`

and to shutdown the RPI3:

`./tz-sleep.sh`

These last two scripts are included in the image file RPI3-TEZOS-070218.img. Additional commands, for example to create an identity or to transfer tezzies from an account
should follow the syntax described in the Tezos documentation (http://doc.tzalpha.net). Typing `./tezos-client man` (and similar for tezos-baker and tezos-endorser) will show a list of the available commands with a brief description.
Some info to store your xtz safely, use the program tezos-signer and additional security measures can be found in these wiki pages [[s-1]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-1%5D-Simple-instructions-to-bake-and-keep-(most-of)-your-tezzies-offline), [[s-2]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-2%5D-Learn-how-to-use-the-tezos-signer-program-with-a-tcp-port-or-a-unix-socket), [[s-3]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-3%5D-Few-steps-to-increase-security-of-the-baker-account-without-a-ledger-nano).

**NOTE**: On the betanet-mainnet it may be more effective to simply run the various tezos program on different console/terminals skipping the X-windows/GUI altogether. Just use Ctrl-Alt-F1, Ctrl-Alt-F2, Ctrl-Alt-F3, etc... to interact with different terminals.

***

If the Tezos program needs to be reinstalled (for example when there is a new version available or to switch from the zeronet to the betanet-mainnet version), first remove the tezos folder:

`rm -rf /home/tzuser/tezos`

If this is not an upgrade but a switch from one version to another, the previous blockchain should be removed with:\
`rm /home/tzuser/.tezos-node/store/*`\
and\
`rm /home/tzuser/.tezos-node/context/*`\
as well as the identity of the node with:\
`rm /home/tzuser/.tezos-node/identity.json`

Then follow the instructions on [page [c]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-betanet-mainnet-and-zeronet-(revised-11-22-18)).
***
**WARNING**
To run Tezos on the mainnet with RPI3 the blockchain data in _./.tezos-node/store_ and _./.tezos-node/context_ MUST be stored on an external USB storage device (SD card or HD). See [page [f]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit) to easily setup the external storage unit.

***

I encourage to explore the system by opening additional text shells, in particular have a look at the
files that I modified, _config.json_ located in /home/tzuser/.tezos-node and the kernel configuration file _sysctl.config_ located in the folder /etc.
It is probably wise to update the OS from time to time, type:

`sudo dnf upgrade` (followed by the root password)

and update the firmware with:\
`rpi-firmware-update`

Password for user tzuser is: tzuser\
Password for root/superuser is: tothemoon

(no need to say that they should be changed)