# Read-only wallet scenario

## Overview
The intention of this scenario is to have a some kind of monitoring wallet,  which can provide info about the list of the transactions, possibly, the list of UTXO, but without any ability to create or accept a new transaction and without access to any secrets.

In this scenario user should have:
* a regular wallet connected to the node, but initialized in the way, that it has separate storage for private data (master key) and for public data. User should be able to get this public database and provide it to monitoring wallet. 
* a read-only wallet api server, also connected to the node. It should have access to the public data only. This server should have set up Access control list (ACL).

## Setup

1. Init regular wallet with separated private data (--cold_wallet flag allows us to do this)

      `beam-wallet init --cold_wallet`

      it creates new wallet with two databases: `wallet.db` for public data and `wallet.db.private` for private.

1. Create "own" node for this wallet, for this you should export wallet's owner key and pass it to the node. This will let this wallet get notifications about UTXO which belong to this wallet.

      `beam-wallet export_owner_key`

      `beam-node --owner_key=<output from previous command> --peer=<url to existing node on target network>`

1. Use this wallet for sending/receiving beams. It should work as regular BEAM wallet with no exceptions. You even may put `wallet.db` and `wallet.db.private` to the application data folder of UI wallet and it should work.
1. Copy `wallet.db` to monitoring server.
1. [Setup access to you wallet API](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API#user-authorization).
1. Launch wallet API server.

`wallet-api -n <url of a node with port> --port=<port> --use_acl=1 --acl_path=wallet_api.acl`

This wallet API server should allow to perform:

```
validate_address
addr_list
delete_address
edit_address
tx_status
tx_list
tx_cancel
wallet_status
get_utxo
```

whereas the following methods should be prohibited

```
create_address
tx_send
tx_split
```