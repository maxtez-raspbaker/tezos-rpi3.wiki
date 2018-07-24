
Here there are 3 independent steps that can be applied to keep the baking account (see page [s-1]) a bit more safe. The 3-accounts scheme described on page [s-1] is highly recommended but not necessary for the implementation of the following steps. Part I and Part II here below are based on the use of the tezos-signer daemon and a unix socket connection, therefore the following instructions are easier to understand after digesting the discussion on page [s-2].

***
PART I: set the access to the baker secret key only with root privilege\
If the _secret\_keys_ file stored in the folder ./.tezos-signer can be accessed only with root/administrator privilege,
a possible intruder has to break in the machine but also acquire root access (and since the key is encrypted also decrypt the key). In addition the machine can be left unattended without fear that a physical intruder can export the secret key of the baker, for example on a usb flash drive.\
The method uses a unix socket connection (see page [s-1] for details). The first step is to copy the key files in ./.tezos-signer, if the folder does not exist, then as a <[]()user[]()> (e.g. tzuser) from /home/tzuser, type `mkdir .tezos-signer`. Now the _secret\_keys_ file can be removed from the original location, ./tezos-client.
Launch the tezos-signer program:\
`./tezos-signer -d /home/tzuser/.tezos-signer launch local signer -s /home/tzuser/.tezos-signer/socket`\
assuming the name of the user is "tzuser". And now establish a connection between the ./.tezos-signer folder where the key is stored and the folder ./.tezos-client where the key will be accessed by the tezos pgroam






***
PART II: encrypt the folder ./.tezos-signer when the machine power is off or when the node is not running\

***
PART III: change the solo-baker account and delegate the contracts to the new baker\