
The content of this page is based on the contribution of few articles on this topic, [{1}](https://www.ocamlpro.com/2018/11/21/an-introduction-to-tezos-rpcs-signing-operations/), [{2}](https://medium.com/@bakenrolls/sending-multiple-transactions-in-one-batch-using-tezos-rpc-6cab3a21f254), [{3}](https://medium.com/chain-accelerator/how-to-use-tezos-rpcs-16c362f45d64).\
There are also libraries such as [eztz](https://github.com/TezTech/eztz) and [ConseilJS](https://github.com/Cryptonomic/ConseilJS) available to perform the same type of operation without the need of the Tezos software.

The idea here is to show how to forge and sign, for example a transaction, on a machine offline using only the Tezos software (rpc). The machine is connected through a local network to a second machine running a Tezos node live (the second machine is on the internet). This is not a strict requirement but it will facilitate certain steps of the procedure.

The strict requirement is that the machine forging the operation also needs to run a Tezos node with the latest protocol, even if it is offline and obviously no peers can be found (_p2p.maintenance: Too few connections (0)_).      
Once the node is launched, we can retrieve the protocol hash:

`/home/<user>/tezos/tezos-client rpc get /chains/main/blocks/head/protocols`

the output is something like this:\
_output:_\
_{ "protocol": "Pt24m4xiPbLDhVgVfABUjirbmda3yohdN82Sp9FeuAXJ4eV9otd",_\
  _"next_protocol": "Pt24m4xiPbLDhVgVfABUjirbmda3yohdN82Sp9FeuAXJ4eV9otd" }_

The parameters associated to the protocol are shown using the following command:

`/home/<user>/tezos/tezos-client rpc get /chains/main/blocks/head/context/constants`

Among the various parameters the constant useful for forging an operation is: "hard_gas_limit_per_operation": "800000".    
Next we need the counter of the operations performed by the account that we want to use for the transaction. This information should be retrieved from the second machine. Assuming that the local ip address of the second machine is for example 192.168.0.9 and the file _config.json_ of this second machine includes a line like this: _"rpc": {"listen-addr": "192.168.0.9:8736"_ where the port 8736 is arbitrary (see also [step F-24) on page [b]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-(aarch64-armv8)-to-run-Tezos-starting-from-the-plain-OS-(revised-09-02-19))), the following command can be used on the offline machine to send a request to the second machine:

`/home/<user>/tezos/tezos-client -addr 192.168.0.9 -port 8736 rpc get /chains/main/blocks/head/context/contracts/tz-address-of-the-sender/counter`

where the output is for example _"2233"_ (some info [here](https://tezoscapstone.com/curriculum/part7.html)).    
We also need the hash of the head of the Tezos chain using:

`/home/<user>/tezos/tezos-client --addr 192.168.0.9 -port 8736 rpc get /chains/main/blocks/head/hash`

the output is something like this: _BLQG6Z3Q58HJ2vsrskk7Py1zjPeuMPSwvKWcWL9qgzT4o2tK5Kv_. As far as I understand an operation can be injected from a branch of the network that is not older than ~60 blocks, that means that the above hash code is usable to inject an operation within ~60 minutes from the above inquire (~1 block per minute).        
To forge the operation (for example a transfer of 0.5 XTZ, or 500000 mutez) on the offline machine, the command would be similar to this:

`/home/<user>/tezos/tezos-client rpc post /chains/main/blocks/head/helpers/forge/operations with   '{"branch": "BLQG6Z3Q58HJ2vsrskk7Py1zjPeuMPSwvKWcWL9qgzT4o2tK5Kv","contents":[{"kind":"transaction","source":"tz-address-of-the-sender","destination":"tz-address-of-the-recipient","fee":"1284","counter":"2234","gas_limit": "10300","storage_limit":"0","amount":"500000"}]}'`

and the output data would be something like this:

_"5ac6c138159603caf6cb86edecf17cb97fcdbb40c4565e1a1b6473b8c49bf3a0080000c7e427bcb6dbbd87e98b7282cd60b6ad85e12f20840ad0d90cbc5000a0c21e0000bc569ac8f60a30b1c78529f5322b92702cd4b33600"_

Note that the counter has been increased by one. The _"fee"_ is the cost of a transfer, for example to a non-empty account, defined by the current protocol. _"gas_limit"_ seems arbitrary, however as will be shown later, it can be tested before injecting the operation, and eventually adjusted. _"storage_limit"_ is set to zero since it is not needed for a transfer.

The next step is to sign the data on the offline machine:

`/home/<user>/tezos/tezos-client sign bytes 0x035ac6c138159603caf6cb86edecf17cb97fcdbb40c4565e1a1b6473b8c49bf3a0080000c7e427bcb6dbbd87e98b7282cd60b6ad85e12f20840ad0d90cbc5000a0c21e0000bc569ac8f60a30b1c78529f5322b92702cd4b33600 for alias-of-the-sender`

Following this command, the password of the encrypted key of the sender must be provided.
It is assumed that the keys are stored in the default location (/.tezos-client). Note that the the string _0x03_ has been pre-appended to the data. It indicates a generic operation (it is not a baking or endorsing operation). The output looks like this:

_Signature: edsigtkCcLbuypcx613n5eTTanaWVNrQtBWnspEdk7Qk4c8M44hbRr3vSxYwSWqCiAJ8cZQsGwhnMEkv2SCuL1W92Qyy56tc5Ah_

If multiple transactions are needed, it is convenient to use the tezos-signer program because the password is only required once after launching the tezos-signer program. Alternatively one can also use an account stored on a Ledger or another HSM like a Nitrokey HSM 2. In the latter case one needs to use the tezos-HSM-Signer program from Polychain Labs (see [page[g]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bg%5D-Hands-on-the-Nitrokey-HSM-2-and-Tezos-HSM-Signer)).        
When the keys are not stored on a HSM, it is simpler to make a copy of the keys in a new folder (e.g. /.tezos-client0),
then launch the signer:

`/home/max/tezos/tezos-signer -d /home/<user>/.tezos-client0 launch socket signer -p 9792`

where the port 9792 is arbitrary. Then the link to the key should be imported in the default location (/.tezos-client):

`/home/<user>/tezos/tezos-client -d /home/max/.tezos-client0 import secret key alias-of-the-sender tcp://localhost:9792/tz-address-of-the-sender -f`

and now one can sign any number of operations on the machine offline without the need of re-entering the password each time:

`/home/<user>/tezos/tezos-client -R tcp://localhost:9792/tz-address-of-the-sender sign bytes 0x035ac6c138159603caf6cb86edecf17cb97fcdbb40c4565e1a1b6473b8c49bf3a0080000c7e427bcb6dbbd87e98b7282cd60b6ad85e12f20840ad0d90cbc5000a0c21e0000bc569ac8f60a30b1c78529f5322b92702cd4b33600 for alias-of-the-sender`

and the output is something like this:

_Signature: sigaP9DYh5Ygm3wrnnWRcPqHDyc2KxCsvHSYt1P4k5bnL6kseqMA1MsVhXUEav4pxG7sPf2BzzQ8xFhQs8MMo4DvtyBZ24aY_

Note that the signature is slightly different from the one obtained without the tezos-signer even though the data and the signer are the same. We can verify that the signature is correct:

`/home/<user>/tezos/tezos-client check that 0x035ac6c138159603caf6cb86edecf17cb97fcdbb40c4565e1a1b6473b8c49bf3a0080000c7e427bcb6dbbd87e98b7282cd60b6ad85e12f20840ad0d90cbc5000a0c21e0000bc569ac8f60a30b1c78529f5322b92702cd4b33600 was signed by alias-of-the-sender to produce edsigtkCcLbuypcx613n5eTTanaWVNrQtBWnspEdk7Qk4c8M44hbRr3vSxYwSWqCiAJ8cZQsGwhnMEkv2SCuL1W92Qyy56tc5Ah`

or, if we have used the tezos-signer: 

`/home/<user>/tezos/tezos-client check that
0x035ac6c138159603caf6cb86edecf17cb97fcdbb40c4565e1a1b6473b8c49bf3a0080000c7e427bcb6dbbd87e98b7282cd60b6ad85e12f20840ad0d90cbc5000a0c21e0000bc569ac8f60a30b1c78529f5322b92702cd4b33600 was signed by alias-of-the-sender to produce sigaP9DYh5Ygm3wrnnWRcPqHDyc2KxCsvHSYt1P4k5bnL6kseqMA1MsVhXUEav4pxG7sPf2BzzQ8xFhQs8MMo4DvtyBZ24aY`

In both case the output would be the same: _Signature check successfull._       
We can simulate the operation to check whether everything is correct and to find out the real gas requirement by poking the second machine by using this command from the one that is offline:

`/home/<user>/tezos/tezos-client -addr 10.0.0.8 -port 8736 rpc post /chains/main/blocks/head/helpers/scripts/run_operation with '{"branch":"BLQG6Z3Q58HJ2vsrskk7Py1zjPeuMPSwvKWcWL9qgzT4o2tK5Kv","contents":[{"kind":"transaction","source":"tz-address-of-the-sender","destination":"tz-address-of-the-recipient","fee": "1284","counter":"2234","gas_limit":"10300","storage_limit":"0","amount": "500000"} ],"signature":"edsigtkCcLbuypcx613n5eTTanaWVNrQtBWnspEdk7Qk4c8M44hbRr3vSxYwSWqCiAJ8cZQsGwhnMEkv2SCuL1W92Qyy56tc5Ah" }'`

We could have also used the signature obtained with the tezos-signer (_sigaP9DYh5Ygm3wrnnWRcPqHDyc2KxCsvHSYt1P4k5bnL6kseqMA1MsVhXUEav4pxG7sPf2BzzQ8xFhQs8MMo4DvtyBZ24aY_) to produce the same response.     
Part of the output is something like this:

_...._\
_...._\
            _"operation_result":_\
              _{ "status": "applied",_\
                _"balance_updates":_\
                  _[ { "kind": "contract",_\
                      _"contract": "tz-address-of-the-sender",_\
                      _"change": "-500000" },_\
                    _{ "kind": "contract",_\
                      _"contract": "tz-address-of-the-recipient",_\
                      _"change": "500000" } ], "consumed_gas": "10200" } } } ],_\
  _"signature":_\
    _"edsigtkCcLbuypcx613n5eTTanaWVNrQtBWnspEdk7Qk4c8M44hbRr3vSxYwSWqCiAJ8cZQsGwhnMEkv2SCuL1W92Qyy56tc5Ah" }_

The important outcome is that the operation has been successfully applied (_"status": "applied"_) and that the 
_consumed_gas": "10200"_ is slightly below the gas we have used for the operation (10300). If the gas needs to be adjusted, then we need to forge a new operation and repeat the steps up to this point.

The operation can also be pre-applied with the final parameters (in this case we keep the original gas value): 

`/home/<user>/tezos/tezos-client -addr 192.168.0.9 -port 8736 rpc post /chains/main/blocks/head/helpers/preapply/operations with '[{"protocol":"Pt24m4xiPbLDhVgVfABUjirbmda3yohdN82Sp9FeuAXJ4eV9otd","branch":"BLQG6Z3Q58HJ2vsrskk7Py1zjPeuMPSwvKWcWL9qgzT4o2tK5Kv","contents":[{ "kind": "transaction","source":"tz-address-of-the-sender","destination":"tz-address-of-the-receiver","fee":"1284","counter": "2234","gas_limit":"10300","storage_limit":"0","amount":"500000"}],"signature":"edsigtkCcLbuypcx613n5eTTanaWVNrQtBWnspEdk7Qk4c8M44hbRr3vSxYwSWqCiAJ8cZQsGwhnMEkv2SCuL1W92Qyy56tc5Ah"}]'`

and make sure that _"operation_result": { "status": "applied"_ is confirmed.
Before actually injecting the operation, the signature must be converted from base58check format (_edsigxxx_ or _sigxxx_) to a binary format (like the data). Also part of the head and tail of the string should be removed 
(see [{1}](https://www.ocamlpro.com/2018/11/21/an-introduction-to-tezos-rpcs-signing-operations/)).       
The following bash script does the job:

_#! /bin/bash_

_# binary ouput (cutted properly) is the same using either of the two signatures below_\
_# this is signed with the usual command_\
_sign="edsigtkCcLbuypcx613n5eTTanaWVNrQtBWnspEdk7Qk4c8M44hbRr3vSxYwSWqCiAJ8cZQsGwhnMEkv2SCuL1W92Qyy56tc5Ah"_\
_# this is signed with remote-signer_\
_# sign="sigaP9DYh5Ygm3wrnnWRcPqHDyc2KxCsvHSYt1P4k5bnL6kseqMA1MsVhXUEav4pxG7sPf2BzzQ8xFhQs8MMo4DvtyBZ24aY"_

_echo $sign_

_declare -a base58=(_\
    _1 2 3 4 5 6 7 8 9_\
  _A B C D E F G H   J K L M N   P Q R S T U V W X Y Z_\
  _a b c d e f g h i j k   m n o p q r s t u v w x y z_\
_)_\
_unset dcr; for i in {0..57}; do dcr+="${i}s${base58[i]}"; done_\
_function decodeBase58() {_\
  _echo -n "$1" | sed -e's/^\(1*\).*/\1/' -e's/1/00/g' | tr -d '\n'_\
  _unset hex; while read line; do hex+=$(echo -n $line | tr -d '/ \n'); done \\_       
  _<<< $(dc -e "$dcr 16o0$(sed 's/./ 58*l&+/g' <<<$1)p")_\
  _if [ \`expr $(echo -n $hex | wc -c) % 2` -gt 0 ]; then echo -n "0$hex"; else echo -n $hex; fi_\
_}_
 
_output=$(decodeBase58 $sign)_\
_# echo $output_\
_# use this if signed with the usual command_\
_cut_output=$(echo $output | cut -c11-138)_\
_# use this if signed with remote-signer_\
_# cut_output=$(echo $output | cut -c7-134)_\
_echo "output:" $cut_output_

The script was extracted from [here](https://github.com/figment-networks/tezos-batch-payments/blob/master/tezos-batch-payments.bash), the original source should be [this](https://github.com/grondilu/bitcoin-bash-tools/blob/master/bitcoin.sh).      
Save the above text on a file and make it executable (e.g. `chmod 777 binary_convert.sh`) then run it `./binary_convert.sh`, just replace the input _sign_ string with the the one for the actual operation.
If the remote-signer is used, then comment/uncomment the relevant lines near the end of the program. The output should be the same.        
In this case the output is something like this:

_edsigtkCcLbuypcx613n5eTTanaWVNrQtBWnspEdk7Qk4c8M44hbRr3vSxYwSWqCiAJ8cZQsGwhnMEkv2SCuL1W92Qyy56tc5Ah_\
_output: 5EBBF12C0018EE580172FF31417331CB3F4442F10C18E2945A2FAB07EFA5C8873D09CC94B3FFA6D6A7557F0EF9663F0944A53911F343E37A79E2E7AFDA65370D_  

Finally to inject the operation (for real), simply put together the converted signature and the data in one long string and submit the following command from the offline machine to the active Tezos node (second machine):

`/home/<user>/tezos/tezos-client -addr 192.168.0.1 -port 8736 rpc post /injection/operation?chain=main with '"5ac6c138159603caf6cb86edecf17cb97fcdbb40c4565e1a1b6473b8c49bf3a0080000c7e427bcb6dbbd87e98b7282cd60b6ad85e12f20840ad0d90cbc5000a0c21e0000bc569ac8f60a30b1c78529f5322b92702cd4b336005EBBF12C0018EE580172FF31417331CB3F4442F10C18E2945A2FAB07EFA5C8873D09CC94B3FFA6D6A7557F0EF9663F0944A53911F343E37A79E2E7AFDA65370D"' `

This whole procedure can be automated in a script or a program. The script referenced [earlier](https://github.com/figment-networks/tezos-batch-payments/blob/master/tezos-batch-payments.bash) is a nice example for making automatic payments.

