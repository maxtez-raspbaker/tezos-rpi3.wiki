
The [Nitrokey HSM 2](https://shop.nitrokey.com/shop/product/nitrokey-hsm-2-7) is a tamper-resistant USB hardware storage unit for cryptographic keys. First, I have no affiliation or financial interest in sponsoring any Nitrokey product. 
     
Why not considering other HSM products (e.g. Yubico)? I personally like that both hardware and software are open-source (including the firmware). Other reasons to choose Nitrokey are listed on their [web-site](https://www.nitrokey.com/).

Why not a Ledger? The Nitrokey HSM 2 can store up to 300 ECC keys (Tezos implicit accounts). When used in combination with the [Tezos-HSM-Signer](https://gitlab.com/polychainlabs/tezos-hsm-signer) from Polychain Labs, multiple keys can be enabled at the same time for any type of operation (transaction, voting, baking). Practical use case (discussed later), a Tezos signer machine offline, connected via a local network to multiple Tezos nodes, each one handling a different account. This is actually my RPI3 Tezos setup.


