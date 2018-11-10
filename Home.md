### Welcome to the tezos-RPI3 wiki!
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <img src="https://github.com/maxtez-raspbaker/TZRPI3-logo/blob/master/TZrpi2.jpg" align="center" width="500">

### _Tezos will be the first blockchain technology spreading everywhere through a swarm of tiny machines_

***
Looking for info or willing to share your experience about Tezos self-delegation and baking on RPI3? this is your place! 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Tezos + RPI3 is possible, it is real and it is simple!

&nbsp;&nbsp;&nbsp;A BIG thanks to the _Tezos core development team_ for supporting ARM-based tiny machines

***
**PLEASE NOTE** To successfully run Tezos on the mainnet network the blockchain data MUST be stored on an external USB memory device (e.g. HD, SD card). See [page [f]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit) for info about the setup.
***
To run a Tezos node with RPI3 two options are described in this wiki:
* Download the image file of Fedora 28 tuned for Tezos and follow simple instructions to run Tezos (betanet-mainnet/zeronet) on page [a]\
_please note: the image file contains Fedora aarch32/armv7. On the zeronet baking/endorsing is confirmed to work fine, on the betanet-mainnet endorsing is working, baking has been reported having some problems (see [issue #271 on gitlab](https://gitlab.com/tezos/tezos/issues/271)), I cannot confirm the baking problem on the betanet-mainnet._
 
**or**

* Install Fedora OS (aarch64/armv8) (notes on page [b] follow closely the installation of my Tezos nodes) and use the instructions on page [c] to compile and install Opam, OCaml and Tezos (betanet-mainnet/zeronet).\
_baking/endorsing confirmed to work on the betanet-mainnet and zeronet_

#### betanet-mainnet -> Tezos blockchain with real tezzies (xtz).
#### zeronet -> Tezos blockchain with virtual xtz, useful for experimenting and running tests.

For info/requests/questions: maxtez.raspbaker@gmail.com

***

#### tezos-RPI3 notes (the list of pages is available clicking the button "*Pages*" on the upper right side)

* [[a] Instructions to install Fedora OS(aarch32/armv7) tuned for Tezos from an image file and run the Tezos programs (zeronet or betanet-mainnet) revised 08-08-18](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Ba%5D-Instructions-to-install-Fedora-OS(aarch32-armv7)-tuned-for-Tezos-from-an-image-file-and-run-the-Tezos-programs-(zeronet-or-betanet-mainnet)-revised-08-08-18)
* [[b] Notes to setup a RPI3 with Fedora OS (aarch64 armv8) to run Tezos starting from the plain OS (revised 08-25-18)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-(aarch64-armv8)-to-run-Tezos-starting-from-the-plain-OS-(revised-08-25-18))
* [[c] Some unpolished instructions on installing OCaml and compiling Tezos for the betanet-mainnet and zeronet (revised 08-07-18)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-betanet-mainnet-and-zeronet-(revised-08-07-18))
* [[d] How to move data in out the node with ssh disabled using an external drive (HD or USB flash drive)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bd%5D-How-to-move-data-in-out-the-node-with-ssh-disabled-using-an-external-drive-(HD-or-USB-flash-drive))
* [[e] How to clone the SD card and shrink the image](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Be%5D-How-to-clone-the-SD-card-and-shrink-the-image)
* [[f] Run Tezos with blockchain data stored on a usb external storage unit](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit)
* [[g] Updates](https://github.com/maxtez-raspbaker/tezos-RPI3/wiki/%5Bg%5D-Updates)
* [[s-1] Simple instructions to bake and keep (most of) your tezzies offline](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-1%5D-Simple-instructions-to-bake-and-keep-(most-of)-your-tezzies-offline)
* [[s-2] Learn how to use the tezos signer program with a tcp port or a unix socket](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-2%5D-Learn-how-to-use-the-tezos-signer-program-with-a-tcp-port-or-a-unix-socket)
* [[s-3] Few steps to increase security of the baker account without a ledger nano](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-3%5D-Few-steps-to-increase-security-of-the-baker-account-without-a-ledger-nano)
* [[tz] Probability, baked blocks, frozen deposit and rewards (part I and part II)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Btz%5D-Probability,-baked-blocks,-frozen-deposit-and-rewards-(part-I-and-part-II))


***
<!--- 
### Various links to Tezos stuff (partial list):
* [Tezos (The Code)](https://gitlab.com/tezos/tezos)
* [Tezos Home (more coming soon)](https://tezos.com)
* [Tezos Foundation](https://tezosfoundation.ch/)
* [Tezos Commons Foundation](https://tezoscommons.org/)
* [Developer Resources](http://doc.tzalpha.net/)
* [Tezos Help](https://www.tezos.help/)
* [Tezos on Reddit](https://www.reddit.com/r/tezos/)
* [Tezos.community](https://forums.tezos.community)
* [Network explorer (more available in Tezos Rocks)](http://tzscan.io/)
* [Tezos Rocks](https://tezos.rocks/)
* [Tezos News](https://TezosNews.us/)
* [Tezos on Riot](https://riot.im/app/#/room/#tezos:matrix.org)
* [Tezos Brainstorm Foundry](https://trello.com/tezosbrainstormfoundry)
* [Tezos blue wallet](http://tezos.blue/)
* [Tezos faucet](https://faucet.tzalpha.net/)
* [Tezbox wallet](https://tezbox.github.io/)
* [Tezbridge (Tezos entry point with a browser)](https://github.com/tezbridge/tezbridge.github.io)
* [Tezzigator (Tezos Delegate, more available elsewhere)](https://tezzigator.com/)
* [Tezos China](https://www.tezcn.com/)
* [Tezos Korea](http://cafe.naver.com/tezos/)
* [Tezos Latino](http://tezos.lat/)
* [Chainomatic](https://www.chainomatic.com/)
* [OCaml](http://ocaml.org/)
* [Michelson Smart Contracts](https://www.michelson-lang.com/)
* [Liquidity Smart Contracts](http://www.liquidity-lang.org/)
* [Tezos good stuff](https://martin.pospech.cz/post/)
* [Tezos store](https://shop.spreadshirt.com/tezos-store/)

***
  --->

Contributions to these pages from anyone in the Tezos and github communities are welcome.

https://help.github.com/articles/changing-access-permissions-for-wikis/


