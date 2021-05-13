# Beam Fierce Fermion 6.0 Upgrade Guide for pools and exchanges
## Confidential Assets

Beam supports Confidential Assets (CA) since hard fork 2, but this feature had limited ability to be used in real life applications. Starting from the version 6.0 Beam Wallet adds ability to create smart contracts which make CA more usable and very important feature in Beam infrastructure. We already have [API](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API#assets-support) to work with CA, but it was disabled by default. 

## New address types

API now has a support of the new address types which were introduced earlier in CLI and Desktop wallets. These addresses are `base58` encoded and they allows to add info to transaction and make max privacy and offline transaction, also, we still have old hex based SBBS address.

## Lelantus MW


## Updating wallet API
1. Download new binaries of the wallet API.

1. Enable CA support.

    * run new binary with `--enable_assets`. With this flag your wallet starts to accept transactions with Confidential Assets 

    ```
        ./wallet-api --enable_assets -n <node address>
    ```
    * updated the codebase. Methods `get_utxo`, `tx_list` and `wallet_status` now has `"assets"` parameter, if you pass `"assets": true` these methods return data related to CA. If you wish to send or split CA you should specify `"asset_id"` parameter. Also there are some new methods which provide CA specific functionality (`get_asset_info`, `tx_asset_info`, `tx_asset_issue`, `tx_asset_consume`). Please, see [wallet API documentation](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API) for more details.
        * add `"assets": true` parameter to `get_utxo` method to view assets 

        `-->`
        ```json
        {
            "jsonrpc":"2.0", 
            "id": 6,
            "method":"get_utxo",
            "params" :
            {
                "count": 10,
                "skip": 0,
                "assets": true,           // <------------ report assets
                "sort": {
                    "field": "amount",
                    "direction": "asc"
                },
                "filter": {
                    "asset_id": 1         // <------------ filter assets with ID 1
                }
            }
        }
        ```
        * add `"assets": true` parameter to `tx_list` method, to view report transaction list including transactions with assets

        `-->`
        ```json
        {
            "jsonrpc":"2.0", 
            "id": 8,
            "method":"tx_list",
            "params":
            {
                "filter" :             // <--------------- you can filter buy asset_id here
                {
                    "status":4,
                    "height":1055,
                },
                "skip" : 0,
                "count" : 10,
                "assets": true         // <--------------- report assets too
            }
        }
        ```
  
        * add `"assets": true` parameter to `wallet_status` method, to get status of the wallet and its balance in different CAs and BEAM

        `-->`
        ```json
        {
            "jsonrpc":"2.0", 
            "id": 6,
            "method":"wallet_status",
            "params": {
                "assets" : true
            }
        }
        ```

2. Newer address type support
    * Please, see [documentation](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API#create_address) if you wish to generate new address types.
    * if you wish to send to `offline`, `max_privacy` and `public_privacy` addresses then you should enable lelantus in your wallet.
    * regex for the address is:
    ```
    /[0-9a-zA-Z]{1,1000}/
    ```

3. Enable Lelantus MW
    * run new binary with `--enable_lelantus`. With this flag your wallet is able to send UTXO via shielded pool.

    ```
        ./wallet-api --enable_lelantus -n <node address>
    ```


   
 