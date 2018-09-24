\
\
Here some bare bones info to install OCaml and Opam and compile Tezos for the betanet-mainnet or zeronet.

Preliminary step: as a root/superuser install the following Fedora packages:\
`dnf install libev-devel rsync mercurial darcs hidapi hidapi-devel bubblewrap gmp gmp-devel which`


***

**Part I** Install or update OCaml (version 4.06.1) and Opam (version 2.0.0).\
The following steps apply also if you have already installed Fedora 28 (aarch32/armv7) using the image file provided in this wiki pages (RPI3-TEZOS-050618.img).

Install the necessary opam program, as a _root/superuser_ type:

<!-- `wget https://raw.github.com/ocaml/opam/master/shell/opam_installer.sh -O - | sh -s /usr/local/bin`-->
(aarch32/armv7)\
`wget https://github.com/ocaml/opam/releases/download/2.0.0-rc4/opam-2.0.0-rc4-armhf-linux`\
then type\
`cp opam-2.0.0-rc4-armhf-linux /usr/local/bin/opam`

or\
(aarch64/armv8)\
`wget https://github.com/ocaml/opam/releases/download/2.0.0-rc4/opam-2.0.0-rc4-arm64-linux`\
then type\
`cp opam-2.0.0-rc4-arm64-linux /usr/local/bin/opam`

\
and\
`chmod 755 /usr/local/bin/opam`

then as a <[]()user[]()> move to the folder _/home/<[]()user[]()>_ and type:

`opam init --bare`

this will initialize Opam and prepare the installation of OCaml (the current version of OCaml needed by Tezos is 4.06.1).                                                                                                                                                             To have a look at the existing configuration the following 2 commands can be used:\
`opam show`\
`opam config list`

and to update the list of available OCaml packages type:\
`opam update`

then create a switch for tezos that will install OCaml 4.06.1:\
`opam switch create tezos ocaml-base-compiler.4.06.1`
 
The process may take a while.

In case OCaml 4.06.1 is not the default installed version (find out with `opam switch list`), for example if tezos is not associated with the correct OCaml version, then as a <[]()user[]()> type:

`opam switch remove "tezos"`

and create a new one:

`opam switch create tezos ocaml-base-compiler.4.06.1`

and update the shell environment variables with: \
`eval $(opam env)`

To save some space remove any OCaml version that is not 4.06.1, for example:

`opam switch remove 4.04.2`

***

**Part II** Compile and install Tezos (betanet-mainnet/zeronet) \
The procedure to compile and install tezos is much smoother than before. To get Tezos for the betanet/zeronet, as a <[]()user[]()> move to this location _/home/<[]()user[]()>_ and remove the existing folder named _/home/<[]()user[]()>/tezos_:\
`rm -rf tezos`

then get the latest copy of tezos for the betanet-mainnet or zeronet:

`git clone -b mainnet https://gitlab.com/tezos/tezos.git`\
or\
`git clone -b zeronet https://gitlab.com/tezos/tezos.git`

then type: 

`make build-deps`\
The process may take a while. 

Then type:

`make`

The last two steps should be completed without errors. Look in the folder _/home/tzuser/tezos_ for the green light! e.g. _tezos-node_, _tezos-client_ and few others.


***
To start the Tezos node and the various Tezos programs, see wiki [page [a] (section: Running Tezos programs)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Ba%5D-Instructions-to-install-Fedora-OS(aarch32-armv7)-tuned-for-Tezos-from-an-image-file-and-run-the-Tezos-programs-(zeronet-or-betanet-mainnet)-revised-08-08-18)




 