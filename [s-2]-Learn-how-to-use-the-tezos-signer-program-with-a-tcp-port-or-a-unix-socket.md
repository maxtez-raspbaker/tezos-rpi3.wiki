
The keys of the various account are stored by default in 3 files: _public\_keys_, public_key\_hashs and _secret\_keys_ located in the folder ./.tezos-client. The _tezos-signer_ daemon allows for remote access of these files. In this way they do not need to be kept in the default location. 

For example if the keys are stored on a different machine with no internet access, using the _tezos-signer the keys can be retrieved after opening a tcp port and establishing a connection between the isolated machine storing the keys and the machine running the tezos node. The keys never leave the isolated machine.

With the unix socket the keys are stored in a different folder on the machine running the node. This folder and the files can be protected in various ways, as it will be shown later.

**It is strongly recommended to try experimenting first on the zeronet network (virtual xtz) before making real changes on the betanet-mainnet (real xtz)**
***
**_tezos-signer_ with a tcp port**

The easiest way to understand how it works is with examples. \
In the first example the public key of a user called "tzuser1" is imported from a remote host with a certain IP address. 
In this test case the remote host is actually the local machine, in this way the localhost IP address 127.0.0.1 can be used to make the tcp connection on port 22000 (arbitrary number). The _public\_key_ file is removed from the default location ./.tezos-client and a copy of the file is put in the folder ./tezos-signer on the "remote machine".\
On a text shell type:\
`./tezos-signer launch socket signer -a 127.0.0.1 -p 22000`  \
and on a different text shell  \
`./tezos-client import public key tzuser1 tcp://127.0.0.1:22000/tz1---pkh--- -f`

the flag "-f" at the end, is used to force the import command and replace any existing key data
The above command will create a new _public\_keys_ file in /home/tzuser/.tezos-client with the following content:
 
_[ { "name": "tzuser1",_  
    _"value":_  
      _{ "locator":_  
          _"tcp://127.0.0.1:22000/tz1----pkh----",_  
        _"key": "edpk---public-key---" } } ]_

Every time the public key is needed, it will be retrieved from the remote location using the tcp connection with IP 127.0.0.1 and port 22000.

In the second example the secret key of "tzuser1" is imported from the same "remote machine" and the programs _tezos-baker-xxx_ and _tezos-endorser-xxx_ are launched accessing the keys through the tcp port connection.
Note that in the new version of tezos the baker and endorser programs assume differet names on the zeronet and betanet-mainnet.
On the zeronet they are called _tezos-baker-alpha_ and _tezos-endorser-alpha_, on the betanet-mainnet
they are called _tezos-baker-002-PsYLVpVv_ and _tezos-endorser-002-PsYLVpVv_.\
As it was done before with the _public\_keys_ file, now the _secret\_keys_ file is copied on the "remote machine" 
in the folder ./.tezos-signer and it is removed from the local machine folder ./.tezos-client.
The tezos-signer daemon is launched:\
`./tezos-signer launch socket signer -a 127.0.0.1 -p 22000`  \
If the secret key is password protected (encrypted), tezos-signer will ask to provide the password.
In a different text shell inport the secret key of "tzuser1" by typing:\
`./tezos-client import secret key tzuser1 tcp://127.0.0.1:22000/tz1-----pkh----- -f`

This command will create a _secret\_keys_ file in /.tezos-client with the following content:

_[ { "name": "tzuser1",_  
    _"value": "tcp://127.0.0.1:22000/tz1-----pkh-----" } ]_

Note that the _secret\_keys_ file does not contain the data of the secret key just the information to connect to the remote location.
The _public\_keys_ in /home/tzuser/.tezos-client will look like this:

_[  { "name": "max00",_  
    _"value":_  
      _{ "locator":_  
          _"tcp://127.0.0.1:22000/tz1-----pkh-----",_  
        _"key": "edpk---public-key---" } } ]_


Now with _./tezos-signer_ running (and the tezos-node running), in a new text shell launch the baking manager program:  \
`./tezos-baker-xxx -R tcp://127.0.0.1:22000/tz1----pkh---- run with local node /home/tzuser/.tezos-node tzuser1`  
and the endorsing manager:  \
`./tezos-endorser-xxx -R tcp://127.0.0.1:22000/tz1-----pkh---- run tzuser1`

Every time the baker is selected for endorsing/baking the signature operation is handled by the _tezos-signer_ daemon and the secret key is accessed remotely using the tcp port.

***
**_tezos-signer_ with a unix socket**

The second example described above here is tuned to make use of the unix socket. In this case there is no remote machine, but the key data are stored locally in a different folder (same as before ./.tezos-signer but locally).
As it will be shown in a different wiki page, additional security can be applied on this folder.
First copy the _secret\_keys_ file in ./.tezos-signer and remove it from ./.tezos-client.
Then launch the tezos-signer program using a socket connection:\
`./tezos-signer launch local signer -s /home/tzuser/.tezos-signer/socket`  

As in the tcp example, if the secret key is encrypted, the program will ask to provide the password.
Then to import the secret key of "tzuser1", type:\
`./tezos-client import secret key tzuser1 unix:/home/tzuser/.tezos-signer/socket?pkh=tz1-----pkh----- -f`

The _secret\_keys_ file in /home/tzuser/.tezos-client now looks like this:  

_[{ "name": "tzuser1",_  
    _"value":_  
      _"unix:/home/tzuser/.tezos-signer/socket?pkh=tz1-----pkh----" }]_

Note that the secret key is not stored in this file, just the unix socket address.
The _public_keys_ file in /home/tzuser/.tezos-client will look like this:  

  _[{ "name": "tzuser1",_  
    _"value":_  
      _{ "locator":_  
          _"unix:/home/tzuser/.tezos-signer/socket?pkh=tz1-----pkh----",_  
        _"key": "edpk---public-key---" } }]_

Now the bake and endorser managers can be launched using the unix socket:\
`./tezos-baker-xxx -R unix:/home/tzuser/.tezos-signer/socket?pkh=tz1----pkh---- run with local node /home/tzuser/.tezos-node tzuser1`  

and in another text shell:  \
`./tezos-endorser-xxx -R unix:/home/tzuser/.tezos-signer/socket?pkh=tz1-----pkh---- run tzuser1`

If the endorsement program fails with _Error: wrong predecessor_, it helps to add the flag `--endorsement-delay 5` at the end of the tezos endorser command, e.g. `./tezos-endorser-xxx -R unix:/home/tzuser/.tezos-signer/socket?pkh=tz1-----pkh---- run tzuser1 --endorsement-delay 5`. The number can be further reduced (I think the default is 10 seconds)

Final remark, every time the _tezos-signer_ program is launched with the unix socket, a socket file is created in the folder ./.tezos-signer. If the program is stopped, the socket file remains and it needs to be deleted before restarting the program.

***
To use the unix socket with the image file described on page [a], the tezos-signer should be launched independently on another text shell with the following command:\
`/home/tzuser/tezos/tezos-signer -d /home/tzuser/.tezos-signer launch local signer -s /home/tzuser/.tezos-signer/socket`

In addition the file _tz-start.sh_ should be edited as follow.

**zeronet**\
the following lines should be replaced:

_DISPLAY=$D xterm -geometry 120x40+100+200 -hold -e bash -c "/home/tzuser/tezos/tezos-baker-alpha run with local node /home/tzuser/.tezos-node"&_

_DISPLAY=$D xterm -geometry 120x40+150+300 -hold -e bash -c "/home/tzuser/tezos/tezos-endorser-alpha run"&_

with these 2 lines:

_DISPLAY=$D xterm -geometry 120x40+100+200 -hold -e bash -c "/home/tzuser/tezos/tezos-baker-alpha -d /home/tzuser/.tezos-client -R unix:/home/tzuser/.tezos-signer/socket?pkh=<pkh_baker> run with local node /home/tzuser/.tezos-node <baker_alias>"&_

_DISPLAY=$D xterm -geometry 120x40+150+300 -hold -e bash -c "/home/tzuser/tezos/tezos-endorser-alpha -d /home/tzuser/.tezos-client -R unix:/home/tzuser/.tezos-signer/socket?pkh=<pkh_baker> run <baker_alias>"&_

where _<baker_alias>_ and _<pkh_baker>_ are the alias name of the baker account and the pkh of the baker account.

**betanet-mainnet**\
the following lines should be replaced:

_DISPLAY=$D xterm -geometry 120x40+100+200 -hold -e bash -c "/home/tzuser/tezos/tezos-baker-002-PsYLVpVv run with local node /home/tzuser/.tezos-node"&_

_DISPLAY=$D xterm -geometry 120x40+150+300 -hold -e bash -c "/home/tzuser/tezos/tezos-endorser-002-PsYLVpVv run"&_

with these 2 lines:

_DISPLAY=$D xterm -geometry 120x40+100+200 -hold -e bash -c "/home/tzuser/tezos/tezos-baker-002-PsYLVpVv -d /home/tzuser/.tezos-client -R unix:/home/tzuser/.tezos-signer/socket?pkh=<pkh_baker> run with local node /home/tzuser/.tezos-node <baker_alias>"&_

_DISPLAY=$D xterm -geometry 120x40+150+300 -hold -e bash -c "/home/tzuser/tezos/tezos-endorser-002-PsYLVpVv -d /home/tzuser/.tezos-client -R unix:/home/tzuser/.tezos-signer/socket?pkh=<pkh_baker> run <baker_alias>"&_

where _<baker_alias>_ and _<pkh_baker>_ are the alias name of the baker account and the pkh of the baker account.

