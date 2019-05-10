### NEWS
- ****xx/xx/19**** Coming up next (not just for RPI3): How to store Tezos keys in a hardware security module (hsm) or in [SoftHSM](https://www.opendnssec.org/softhsm/) and use the program [Tezos-hsm-signer](https://gitlab.com/polychain/tezos-hsm-signer) by Polychain Engineering 
- ****05/10/19**** Kernel 5.x.x, new scheduler options. And also SSD, is it worth it? [[g] Updates page](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bg%5D-Updates)
- ****03/27/19**** RPI3 back on the baking track after some tuning of the HDD I/O. See the [[g] Updates page](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bg%5D-Updates)
- ****01/04/19**** In the [[g] Updates page](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bg%5D-Updates) few hints to keep the RPI3 node in sync while running the baking/endorsing daemons (revised 01/27/19)
- ****11/25/18**** Mainnet new protocol (003_PsddFKi3) will start from block 204762. 
See Tezos official note [here](http://tezos.gitlab.io/mainnet/protocols/003_PsddFKi3.html#how-to-apply-the-patch),
and revised compilation instructions on
[page [c]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bc%5D-Some-unpolished-instructions-on-installing-OCaml-and-compiling-Tezos-for-the-mainnet-and-zeronet-(revised-11-24-18))
- ****11/21/18**** Useful and detailed info by Bake'n'rolls and Fabrice Le Fessant (OCamlPRO) on how to forge an operation on the Tezos network. Links [here](https://medium.com/@bakenrolls/sending-multiple-transactions-in-one-batch-using-tezos-rpc-6cab3a21f254) and [here](http://www.ocamlpro.com/2018/11/21/an-introduction-to-tezos-rpcs-signing-operations/)
- ****11/10/18**** TzDutch is kindly providing updated blockchain data for quick sync of the node. Link [here](https://www.tzdutch.com/quicksync/)
- ****11/09/18**** Black screen during the booting process? some info in the Update page [g]
- ****11/04/18**** Feedback on using an external HDD for storage on page [g] Updates
- ****09/24/18**** To keep the RPI3 fully functional on the mainnet, please store the blockchain data on an external storage unit (see page [g] Updates for some info and page [f] for the easy setup of the external storage device.
- ****09/01/18**** Current status of the project on page [g] Updates
- ****08/25/18**** new info: Add zswap to improve cache performance (page [b]). How to store the chain data on an external drive (page [f]). Use of the flag _--endorsement-delay x_ (pages [a], [s-2], [s-3]]
- ****08/09/18**** On page [b] completely revised notes to build a Tezos node with Fedora 28 (aarch64/armv7)
- ****08/08/18**** A little digression, new page [tz] on Probability, baked blocks and frozen deposit 
- ****08/08/18**** New page [e] How to clone the SD card and shrink the image. Also revised pages [a] and [c]
- ****07/24/18**** New page [s-3] describing few steps to increase security of a baker account
- ****07/23/18**** New page [s-2] on using the tezos-signer program with a tcp port or a unix socket
- ****07/20/18**** New page [s-1] simple instructions to bake while keeping (most of) your xtz safe
- ****07/19/18**** An image file of Fedora 28 tuned to run Tezos (mainnet/zeronet) is available on page [a] (not yet compatible with RPI3 B+)

<!---
- ****07/02/18**** This wiki is under renovation, a new image file of Fedora 28 tuned to run Tezos (mainnet/zeronet) will be soon available
- ****07/19/18**** blockchain data from the zeronet network can be downloaded following the link in the Updates page
-->
