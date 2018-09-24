
Here I put some basic simple instructions to setup the necessary accounts to bake your own tezzies safely. I assume a tezos node is available and accessible, regardless of the OS (with or without docker).
For docker users the commands are slightly different, for example (docker) "_./alphanet.sh client_" is equivalent
to (no docker) "_./tezos-client_".

First an overview of the task. The idea is to have a 
[primary_account] (in the [Tezos Dev Res](http://doc.tzalpha.net/introduction/alphanet.html#how-to-bake-on-the-alphanet) 
it is of a type called "implicit") secured offline.
Only a fraction of the total tezzies that are needed for the bonds are kept online in a different account,
which is called [baking_account] (another implicit account).
The rest of the tezzies are transferred from the [primary_account] to another account [secondary_account] (in the Tezos Dev Res it is of a type called "originated" also called "contract") which is managed by the [primary_account] but delegated to the [baking_account].
Once the private key of the [primary_account] is removed from the tezos node, it is impossible to move or "steal" the tezzies stored in the [secondary_account] while they are still contributing to the rolls entitled for baking.

**It is strongly recommended to try experimenting first on the zeronet network (virtual xtz) before making real changes on the betanet-mainnet (real xtz)**

Here is how it is done.\
For the zeronet:\
After acquiring one or more json files (free xtz from the faucet),
the first step is to activate one or more [primary accounts]:

`./tezos-client activate account [primary_account] with [dir]/.tezos-client/tz1---initial-wallet----------------.json`

where _[dir]_ is the location of the json file. 

For the betanet-mainnet use the following commands:\
`./tezos-client import fundraiser secret key <primary_account>`

`./tezos-client activate fundraiser account <primary_account> with <activation key from verification>`

For both zeronet and betanet-mainnet the next step is to generate an empty [baking_account]:

`./tezos-client gen keys [baking_account]`

These commands will create a pair of keys for each account. A password needs to be created and it will be required for any operation started from the baking_account. The public and secret keys of these two accounts are stored in the files _secret_keys_, _public_keys_ and _public_key_hash_ located in in folder _/.tezos-client_. At this point a certain amount of tezzies are transferred to
the [baking_account] to cover for the various deposits that may be needed.
How much? hard to say precisely, one can start with a certain amount
and, while the node is running, see if it is too much or too little, then adjust accordingly (the so-called empirical approach).
In the following example let's assume that the [primary_account]s has/have 20000 xtz in total and
10% is put out for bonds with the following command:

`./tezos-client transfer 2000 from [primary_account] to [baking_account]`

After a minute or two check the balance in the two accounts:

`./tezos-client get balance for [baking_account]`\
`./tezos-client get balance for [primary_account]`

At this point the [baking_account] needs to be registered for baking:

`./tezos-client register key [baking_account] as delegate`

Now the tricky part. We transfer the rest of the xtz in a [secondary_account] that is delegated to the [baking_account] but the manager, who has control over the [secondary_account], is still the [primary_account]. This is the command that will do the job:

`./tezos-client originate account [secondary_account] for [primary_account] transferring 18000 from [primary_account] --delegate [baking_account] --delegatable`

The command should be self-explanatory. The last flag (--delegatable) is highly recommended because it allows in future to change the baker to whom the contract is delegated.\
Find out that everything is correct:

`./tezos-client get manager for [secondary_account]`\
`./tezos-client get delegate for [secondary_account]`

and check again the balance:

`./tezos-client get balance for [baking_account]`\
`./tezos-client get balance for [primary_account]`\
`./tezos-client get balance for [secondary_account]`


Additional info are provided by these commands:\
`./tezos-client list known identities`

the output is something like this:\
_output: tz1-----[primary_account]------_\
_output: tz1-----[baking_account]-------_

and\
`./tezos-client list known contracts`

this is the output:\
_output: KT1------[secondary_account]-------_

where _tz1----_ and _KT1----_ are the public hash tags of the various accounts.
Now the secret key of the [primary_account] can be removed from the node,
and stored in a safe usb flash drive, ledger, paper wallet, etc.
Before removing the key, the file _secret_keys_ looks like this:

_[ { "name": "[primary_account]",_\
     _"value":_\
      _"unencrypted:edsk45Uwb8UwAoHFUdQv8wwZHwYfoUz7Ac7qfCjwPbkAwPxRri8Dmb" },_\
  _{ "name": "baking_account]",_\
    _"value":_\
      _"unencrypted:edsk3KpR233RzJ9EnZHWr2j9ZV8CYFFkhE6Epj1nQZe3Q55HU48koepM" } ]_

after removing the key it looks like this:

_[ { "name": "baking_account]",_\
    _"value":_\
      _"unencrypted:edsk3KpR233RzJ9EnZHWr2j9ZV8CYFFkhE6Epj1nQZe3Q55HU48koepM" } ]_

By removing the secret key that manages the [secondary_account], the xtz in the [secondary_account] will remain safe as long as the key stays in a safe place. In the meantime the xtz are used for baking and nothing else.
A simple test for example is to try a transfer from the [secondary_account] to the [baking_account] (or any other account):\
`./tezos-client transfer 1234 from [secondary_account] to [baking_account]`

the operation will not be completed and an error message will be displayed.

To get a complete view of the [baking_account], this is the command:

`./tezos-client rpc get /chains/main/blocks/head/context/delegates/tz1------[baking-account]-----------`

the output is something like this:

_{ "balance": "2000000002", "frozen_balance": "0",_\
  _"frozen_balance_by_cycle": [], "staking_balance": "20000000002",_\
  _"delegated_contracts": [ "KT1----[secondary-account]----------" ],_\
  _"delegated_balance": "18000000000", "deactivated": false,_\
  _"grace_period": 63 }_

where _balance_ is the xtz in the [baking_account] (2000 xtz), _delegated balance_ the xtz from the [secondary_account] (18000 xtz) and _staking balance_ is the sum of the two (20000 xtz) which is the actual amount considered for baking (2 rolls).
_Grace period_ is the cycle at which the [baking_account] is no longer considered an active baker. It can happen when no baking/endorsing activities are registered for 5 cycles. If this is the case, then simply re-register the delegate account:\
`./tezos-client register key [baking_account] as delegate`

On the zeronet it takes at least 6hrs to have the delegate process activated (currently blocks are created every 20 seconds).
On the betanet-mainnet it takes ~3 weeks. Until then the [baking_account] will have only the deposit funds
(in the example above 2000 xtz) and the account won't be selected for baking or endorsing (no rolls, no baking).
The Tezos block explorer _tzscan.io_ gives a nice overview of the [baking_account],
the current web-link on the zeronet is something like this:\
_zeronet.tzscan.io/tz1------[baking-account]-----------_

When the node is selected for baking/endorsing the previous `rpc get` command will create an output similar to this:

_{ "balance": "1940000002", "frozen_balance": "64000000",_\
  _"frozen_balance_by_cycle":_\
    _[ { "cycle": 61, "deposit": "64000000", "fees": "0",_\
        _"rewards": "2000000" } ], "staking_balance": "20000000002",_\
  _"delegated_contracts": [ "KT1----[secondary-account]----------" ],_\
  _"delegated_balance": "18000000000", "deactivated": false,_\
  _"grace_period": 67 }_

where the _frozen balance_ taken from the [baking_account] is 64 xtz and the _reward_ for this particular block endorsement is 2 xtz.

Final note: since the baking account is password encrypted, the programs _tezos-baking-xxx_ and _tezos-endorsing-xxx_, which manage the baking and endorsing operations, will require to input the password to access the funds when the programs are launched.\
The baking and endorsing managers are called differently on the zeronet and betanet-mainnet. On the zeronet: _tezos-baking-alpha_ and _tezos-endorsing-alpha_, on the betanet-mainnet: _tezos-baking-002-PsYLVpVv_ and _tezos-endorsing-002-PsYLVpVv_ 

Further steps:
- On [page [s-2]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-2%5D-Learn-how-to-use-the-tezos-signer-program-with-a-tcp-port-or-a-unix-socket) Learn how to use the _tezos-signer_ daemon which supervise the baking and endorsing managers.
- On [page [s-3]](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bs-3%5D-Few-steps-to-increase-security-of-the-baker-account-without-a-ledger-nano) Add a bit more security to protect the secret key of the baking account.

