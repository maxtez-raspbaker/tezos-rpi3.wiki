
Here are some basic simple instructions to setup the necessary accounts to bake your own tezzies safely. I assume a tezos node is available and accessible, regardless of the OS (with or without docker).
For docker users the commands are slightly different, for example (docker) "./alphanet.sh client" is equivalent
to (no docker) "./tezos-client".

First an overview of the task. The idea is to have a 
[primary_account](in (TZ Dev Res)[http://doc.tzalpha.net/introduction/alphanet.html#how-to-bake-on-the-alphanet] 
it is called an "implicit account") secured offline.
Only a fraction of the total tezzies that are needed for the bonds are kept online in a different account,
which is called [baking_account] (another implicit account).
The rest of the tezzies are transferred from the [primary_account] to a different account [secondary_account] (in TZ Dev Res it is called an "originated account or contract") which is managed by the [primary_account] but delegated to the [baking_account].
Once the private key of the [primary_account] is removed from the tezos node, it is impossible to move/"steal" the tezzies stored in the [secondary_account] while they are still contributing to the rolls entitled for baking.

Here is how it is done.
After acquiring a json file (betanet) or multiple json files (zeronet),
the first step is to activate one or more [primary accounts]:

`./tezos-client activate account [primary_account] with [dir]/.tezos-client/tz1---initial-wallet----------------.json`

then generate a [baking_account]:

`./tezos-client gen keys [baking_account]`

These commands will create a pair of keys for each account. The private and secret keys of these two accounts are stored in _/.tezos-client_. At this point a certain amount of tezzies are transferred to
the [baking_account] to cover for the various deposits that may be needed.
How much? hard to say precisely, one can start with a certain amount
and while the node is running see if it is too much or too little, then adjust accordingly (the so-called empirical approach).
In the following example let's assume that the [primary_account]s has 20000 xtz and
10% is put out for bonds with the following command:

`./tezos-client transfer 2000 from [primary_account] to [baking_account]`

After a minute or two check the balance in the two accounts:

`./tezos-client get balance for [baking_account]`\\
`./tezos-client get balance for [primary_account]`

At this point the [baking_account] needs to be registered for baking:

`./tezos-client register key [baking_account] as delegate`

Now the tricky part. We transfer the rest of the xtz in a [secondary_account] that is delegated to the [baking_account] but the manager, who has control over it, is still the [primary_account]. This is the command that will do the job:

`./tezos-client originate account [secondary_account] for [primary_account] transferring 18000 from [primary_account] --delegate [baking_account]`

Find out that everything is correct:

`./tezos-client get manager for [secondary_account]`\\
`./tezos-client get delegate for [secondary_account]`

and check again the balance:

`./tezos-client get balance for [baking_account]`\\
`./tezos-client get balance for [primary_account]`\\
`./tezos-client get balance for [secondary_account]`


Additional info with these commands:
`./tezos-client list known identities`

the output is something like this:\\
`output: tz1-----[primary_account]------`\\
`output: tz1-----[baking_account]-------`

and\\
`./tezos-client list known contracts`

this should be the output:\\
`output: TZ1------[secondary_account]-------`

where _tz1----_ and _TZ1----_ are the public hash tags of the various accounts.
Now the public and secret key of the [primary_account] can be removed from the node,
and stored in a safe usb flash drive, ledger, paper wallet, etc.
By removing the key that manages the [secondary_account], the xtz in the [secondary_account] will remain safe as long as the key stays in a safe place. In the meantime the xtz are used for baking and nothing else.
A simple test for example is to try a transfer from the [secondary_account] to the [baking_account] (or any other account):
`./tezos-client transfer 1234 from [secondary_account] to [baking_account]`

the operation will not be completed and an error message will be displayed.

To get a complete view of the [baking_account], this is the command:

`./tezos-client rpc get /chains/main/blocks/head/context/delegates/tz1------[baking-account]-----------`

the output is something like this:\\
`{ "balance": "2000000002", "frozen_balance": "0",`
`  "frozen_balance_by_cycle": [], "staking_balance": "20000000002",`
`  "delegated_contracts": [ "TZ1----[secondary-account]----------" ],`
`  "delegated_balance": "18000000000", "deactivated": false,`
`  "grace_period": 63 }`

where balance is the xtz in the [baking_account] (2000 xtz),
delegated balance the xtz from the [secondary_account] (18000 xtz)
and staking balance, the sum of the two (20000 xtz) which is the
actual amount considered for baking (2 rolls).
Grace period is the cycle at which the [baking_account] is no longer
considered an active baker. It may happen if no baking/endorsing activities
are registered for 5 cycles. In this case simply re-register the delegate account:
./tezos-client register key [baking_account] as delegate

On the zeronet it takes at least 15hrs to have the delegate process activated.
On the betanet it takes ~3 weeks. Until then the [baking_account] will have only the deposit funds
(in the example above 2000 xtz) and the account won't be selected for baking or endorsing (no rolls no baking).
The tezos block explorer tzxscan gives a nice overview of the [baking_account],
the current web-link on the zeronet is something like this:
`http://zeronet.tzscan.io/tz1------[baking-account]-----------`

When the node is selected for baking/endorsing the above command will create an output
similar to this:\\
`{ "balance": "1940000002", "frozen_balance": "64000000",`
`  "frozen_balance_by_cycle":`
`    [ { "cycle": 61, "deposit": "64000000", "fees": "0",`
`        "rewards": "2000000" } ], "staking_balance": "20000000002",`
`  "delegated_contracts": [ "TZ1----[secondary-account]----------" ],`
`  "delegated_balance": "18000000000", "deactivated": false,`
`  "grace_period": 67 }`

where the frozen balance is 64 xtz and the reward for this particular block endorsement is 2 xtz.

The keys of the baking account are still stored 

