**work in progress**

The content of this page is based on the contribution of few articles on the subject, [{1}](https://www.ocamlpro.com/2018/11/21/an-introduction-to-tezos-rpcs-signing-operations/), [{2}](https://medium.com/@bakenrolls/sending-multiple-transactions-in-one-batch-using-tezos-rpc-6cab3a21f254), [{3}](https://medium.com/chain-accelerator/how-to-use-tezos-rpcs-16c362f45d64).\
There are also libraries such as [eztz](https://github.com/TezTech/eztz) and [ConseilJS](https://github.com/Cryptonomic/ConseilJS) available to perform the same type of operation without the need of the Tezos software.

The idea here is to show how to forge and sign, for example a transaction, on a machine offline using only the Tezos software (rpc). The machine is connected through a local network to a second machine running a Tezos node live (the second machine is on the internet). This is not a strict requirement but it will facilitate certain steps of the procedure.

The strict requirement is that the machine forging the operation also needs to run a Tezos node with the latest protocol, even if it is offline and no peers are found (_p2p.maintenance: Too few connections (0)_).      
Once the node is launched, we can retrieve the protocol hash:

`/home/<user>/tezos/tezos-client rpc get /chains/main/blocks/head/protocols`

the output is something like this:\
_output:_\
_{ "protocol": "Pt24m4xiPbLDhVgVfABUjirbmda3yohdN82Sp9FeuAXJ4eV9otd",_\
  _"next_protocol": "Pt24m4xiPbLDhVgVfABUjirbmda3yohdN82Sp9FeuAXJ4eV9otd" }_

The parameters associated to the protocol are shown using the following command:

`/home/<user>/tezos/tezos-client rpc get /chains/main/blocks/head/context/constants`

Among the various parameters the constant useful for forging an operation is: "hard_gas_limit_per_operation": "800000".    
Next we need the counter of the operations performed by the account that we want to use for the transaction. This information should be retrieved from the second machine. Assuming that the local ip address of the second machine is for example 192.168.0.9 and the file _config.json_ of this machine includes a line like this: _"rpc": {"listen-addr": "192.168.0.9:8736"_ where the port 8736 is arbitrary (see also [step F-24) on page [b]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-(aarch64-armv8)-to-run-Tezos-starting-from-the-plain-OS-(revised-09-02-19))), the following command can be used on the offline machine to send a request to the second machine:

`/home/<user>/tezos/tezos-client -addr 192.168.0.9 -port 8736 rpc get /chains/main/blocks/head/context/contracts/tz-address-of-the-sender/counter`

where the output is for example _"2233"_ (some info [here](https://tezoscapstone.com/curriculum/part7.html)).    
We also need the hash of the head of the Tezos chain using:

`/home/<user>/tezos/tezos-client --addr 192.168.0.9 -port 8736 rpc get /chains/main/blocks/head/hash`

the output is something like this: _BLQG6Z3Q58HJ2vsrskk7Py1zjPeuMPSwvKWcWL9qgzT4o2tK5Kv_. As far as I understand an operation can be forget from a branch of the network that is not older than ~60 blocks, that means that the above hash code is usable to inject an operation within ~60 minutes from the above inquire (~1 block per minute).        
Now we can forge the operation (for example a transfer of 0.5 XTZ, or 500000 mutez):

`/home/<user>/tezos/tezos-client -d /home/max/.tezos-client1 rpc post /chains/main/blocks/head/helpers/forge/operations with   '{"branch": "BLQG6Z3Q58HJ2vsrskk7Py1zjPeuMPSwvKWcWL9qgzT4o2tK5Kv","contents":[{"kind":"transaction","source":"tz-address-of-the-sender","destination":"tz-address-of-the-recipient","fee":"1284","counter":"2234","gas_limit": "10300","storage_limit":"0","amount":"500000"}]}'`

and the output data would be something like this:

_"5ac6c138159603caf6cb86edecf17cb97fcdbb40c4565e1a1b6473b8c49bf3a0080000c7e427bcb6dbbd87e98b7282cd60b6ad85e12f20840ad0d90cbc5000a0c21e0000bc569ac8f60a30b1c78529f5322b92702cd4b33600"_

The _"fee"_ is the cost of a transfer to a non-empty account defined by the current protocol.
_"gas_limit"_ seem arbitrary, however as will be shown later, it can be tested before injecting the operation, and eventually adjusted. _"storage_limit"_ is set to zero since it is not needed for a transfer.

The next step is to sign the data on the local machine:

`/home/<user>/tezos/tezos-client sign bytes 0x035ac6c138159603caf6cb86edecf17cb97fcdbb40c4565e1a1b6473b8c49bf3a0080000c7e427bcb6dbbd87e98b7282cd60b6ad85e12f20840ad0d90cbc5000a0c21e0000bc569ac8f60a30b1c78529f5322b92702cd4b33600 for alias-of-the-sender`

Following this command, the password of the encrypted key of the sender must be provided.
It is assumed that the keys are stored in the default location (/.tezos-client). Note that the the string _0x03_ has been pre-appended to the data. It indicates a generic operation (it is not a baking or endorsing operation).

If multiple transactions are needed, it is convenient to use the tezos-signer program because the password is only required once after launching the tezos-signer program. Alternatively one can use an account stored on a Ledger or another HSM like a Nitrokey HSM 2. In the latter case one needs to use the tezos-HSM-Signer progrma from Polychain Labs (see [page[g]]()).


### to be continued...