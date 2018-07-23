
The keys of the various account are stored by default in 3 files: _public\_keys_, public_key\_hashs and _secret\_keys_ located in the folder ./.tezos-client. The _tezos-signer_ daemon allows for remote access to these files that do not need to be in their original form in the default location. 

For example if the keys are stored on a different machine with no internet access, using the _tezos_signer the keys can be retrieved after opening a tcp port and establishing a connection between the isolated machine storing the keys and the machine running the tezos node. The keys never leave the isolated machine.

With the unix socket the keys are stored in a different folder on the machine running the node. This folder and the files can be protected in various ways, as it will be shown later.

***
**_tezos_signer_ with a TCP port**

***
**_tezos_signer_ with a unix socket**