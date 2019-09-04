**work in progress**

The content of this page is based on the contribution of few articles on the subject, [{1}](https://www.ocamlpro.com/2018/11/21/an-introduction-to-tezos-rpcs-signing-operations/), [{2}](https://medium.com/@bakenrolls/sending-multiple-transactions-in-one-batch-using-tezos-rpc-6cab3a21f254), [{3}](https://medium.com/chain-accelerator/how-to-use-tezos-rpcs-16c362f45d64).\
There are also libraries such as [eztz](https://github.com/TezTech/eztz) and [ConseilJS](https://github.com/Cryptonomic/ConseilJS) available to perform the same type of operation without the need of the Tezos software.

The idea here is to show how to forge and sign, for example a transaction, on a machine offline using only the Tezos software (rpc). The machine is connected through a local network to a second machine running a Tezos node live (the second machine is on the internet). This is not a strict requirement but it will facilitate certain steps of the procedure.

The strict requirement is that the machine forging the operation also needs to run a Tezos node with the latest protocol, even if it is offline and no peers are found (_p2p.maintenance: Too few connections (0)_).\ 
Once the node is launched, we can retrieve the protocol hash:

`/home/<user>/tezos/tezos-client rpc get /chains/main/blocks/head/protocols`

the output is something like this:\
_output:_\
_{ "protocol": "Pt24m4xiPbLDhVgVfABUjirbmda3yohdN82Sp9FeuAXJ4eV9otd",_\
  _"next_protocol": "Pt24m4xiPbLDhVgVfABUjirbmda3yohdN82Sp9FeuAXJ4eV9otd" }_

Next we need the counter of the operations performed by the account that we want to use for the transaction. This information should be retrieved from the second machine, assuming that the local ip address of the second machine is for example 192.168.0.9 and the file _config.json_ of this machine includes a line like this: _"rpc": {"listen-addr": "192.168.0.9:8736"_, the following command can be used on the offline machine:

`/home/<user>/tezos/tezos-client -addr 192.168.0.9 -port 8736 rpc get /chains/main/blocks/head/context/contracts/tz-address-of-the-account/counter`




### to be continued...