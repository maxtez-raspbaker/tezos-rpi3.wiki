### Welcome to the tezos-RPI3 wiki!
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <img src="https://github.com/maxtez-raspbaker/TZRPI3-logo/blob/master/TZrpi2.jpg" align="center" width="500">

### _Tezos will be the first blockchain technology spreading everywhere through a swarm of tiny machines_

***
Looking for info or willing to share your experience about Tezos self-delegation and baking on RPI3? this is your place! 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Tezos + RPI3 is possible, it is real and it is (sort of) simple!

&nbsp;&nbsp;&nbsp;A BIG thanks to the _Tezos core development team_ for supporting ARM-based tiny machines

***
**PLEASE NOTE** To successfully run Tezos on the mainnet network the blockchain data MUST be stored on an external USB memory device (e.g. SSD, HDD, SD card). See [page [b]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-(aarch64-armv8)-to-run-Tezos-starting-from-the-plain-OS-(revised-07-04-19)), [page [f]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit-and-create-a-swap-file-on-a-SSD) and [page [g]](https://github.com/maxtez-raspbaker/tezos-RPI3/wiki/%5Bg%5D-UPDATES) for complete info about the setup.
***
To run a Tezos node with RPI3:
* Install Fedora OS (aarch64/armv8) (notes on page [b] follow closely the installation of my Tezos nodes) and use the instructions on page [c] to compile and install Opam, OCaml and Tezos (mainnet/zeronet).\
_baking/endorsing confirmed to work on the mainnet and zeronet_

#### mainnet -> Tezos blockchain with real tezzies (xtz).
#### zeronet -> Tezos blockchain with virtual xtz, useful for experimenting and running tests.

For info/requests/questions: maxtez.raspbaker@gmail.com

***

#### tezos-RPI3 notes (the list of pages is available clicking the button "*Pages*" on the upper right side)

* [[a] To do: create an image of Fedora with Tezos, ready to go, burn and bake](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Ba%5D-To-do:-create-an-image-of-Fedora-with-Tezos,-ready-to-go,-burn-and-bake)
* [[b] Notes to setup a RPI3 with Fedora OS (aarch64 armv8) to run Tezos starting from the plain OS (revised 07-04-19)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-(aarch64-armv8)-to-run-Tezos-starting-from-the-plain-OS-(revised-07-04-19))
* [[c] Some unpolished instructions on installing OCaml and compiling Tezos for the mainnet and zeronet (revised 11-24-18)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-mainnet-and-zeronet-(revised-11-24-18))
* [[d] Bash script to automatically restart Tezos programs wisely](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bd%5D-Bash-script-to-automatically-restart-Tezos-programs-wisely)
* [[e] How to clone the SD card and shrink the image](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Be%5D-How-to-clone-the-SD-card-and-shrink-the-image)
* [[f] Run Tezos with blockchain data stored on a usb external storage unit and create a swap file on a SSD](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bf%5D-Run-Tezos-with-blockchain-data-stored-on-a-usb-external-storage-unit-and-create-a-swap-file-on-a-SSD)
* [[g] Hands on info on the use of the Nitrokey HSM 2 with Tezos HSM Signer](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bg%5D-Hands-on-info-on-the-use-of-the-Nitrokey-HSM-2-with-Tezos-HSM-Signer)
* [[h] How to forge and sign an operation offline with Tezos](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bh%5D-How-to-forge-and-sign-an-operation-offline-with-Tezos)
* [[i] UPDATES](https://github.com/maxtez-raspbaker/tezos-RPI3/wiki/%5Bi%5D-UPDATES)
* [[j] Archived NEWS](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bj%5D-Archived-NEWS)
* [[s-1] Simple instructions to bake and keep (most of) your tezzies offline](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-1%5D-Simple-instructions-to-bake-and-keep-(most-of)-your-tezzies-offline)
* [[s-2] Learn how to use the tezos signer program with a tcp port or a unix socket](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-2%5D-Learn-how-to-use-the-tezos-signer-program-with-a-tcp-port-or-a-unix-socket)
* [[s-3] Few steps to increase security of the baker account without a ledger nano](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-3%5D-Few-steps-to-increase-security-of-the-baker-account-without-a-ledger-nano)
* [[tz] Probability, baked blocks, frozen deposit and rewards (part I, part II and part III)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Btz%5D-Probability,-baked-blocks,-frozen-deposit-and-rewards-(part-I,-part-II-and-part-III))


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


