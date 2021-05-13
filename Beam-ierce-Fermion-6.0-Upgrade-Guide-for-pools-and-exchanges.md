# Beam Fierce Fermion 6.0 Upgrade Guide for pools and exchanges
## Confidential Assets

Beam supports Confidential Assets (CA) since hard fork 2, but this feature had limited ability to be used in real life applications. Starting from the version 6.0 Beam Wallet adds ability to create smart contracts which make CA more usable and very important feature in Beam infrastructure. We already have [API](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API#assets-support) to work with CA, but it was disabled by default. 

## New address types

API now has a support of the new address types which were introduced earlier in CLI and Desktop wallets. These addresses are `base58` encoded and they allows to add info to transaction and make max privacy and offline transaction, also, we still have old hex based SBBS address.

## Lelantus MW

## New API

## tx_asset_issue

Available from v5.0, can be used after Fork2.

Mints new asset coins. You must own the asset and info about the asset should be in a local database. Use [tx_asset_info](#tx_asset_info) to retrieve the latest asset info if necessary. Asset minting is free. You need to pay only regular transaction fee.

`-->`
```json
{
    "jsonrpc": "2.0", 
    "id": 2,
    "method": "tx_asset_issue", 
    "params":
    {
        "value": 6,
        "asset_id": 1
    }
}
```

* `value` how much asset to mint, in asset groth.
* `fee` transaction fee in BEAM groth. Omit to use default fee.
* `asset_id` asset id of the asset to mint. 
* `txId` optional,  provide your own transaction ID.
* `asset_meta` obsolete and removed since v6.0.

You can preselect specific BEAM UTXOs for a transaction fee by adding `coins` array parameter, like `"coins" : ["00057e8eca5673476e6f726d000000000000015d3ef79800", "00057e8eca1233476e6f726d000000000000015d3ef79800"]`

`<--`
```json
{
    "jsonrpc": "2.0", 
    "id": 2,
    "result":
    {
        "txId" : "10c4b760c842433cb58339a0fafef3db"
    }
}
```
Returns transaction id or [error code](#Errors). 

## tx_asset_consume

Available from v5.0 and can be used after Fork2.

Burns existing asset coins. You must own the asset itself as well as asset coins to burn them. You cannot burn asset coins that belong to another wallet. Info about the asset should be in a local database. Use [tx_asset_info](#tx_asset_info) to retrieve the latest asset info if necessary. Asset coins burning is absolutely free. You need to pay only regular transaction fee.

`-->`
```json
{
    "jsonrpc":"2.0", 
    "id": 2,
    "method":"tx_asset_consume", 
    "params":
    {
        "value": 6,
        "asset_id": 1
    }
}
```

* `value` how much asset to burn, in asset groth.
* `fee` transaction fee in BEAM groth, omit for a default fee.
* `asset_id` id of the asset to consume. 
* `txId` optional, provide your own transaction ID
* `asset_meta` obsolete and removed since v6.0

You can preselect specific UTXOs to burn and to pay fee by adding `coins` array parameter, like `"coins" : ["00057e8eca5673476e6f726d000000000000015d3ef79800", "00057e8eca1233476e6f726d000000000000015d3ef79800"]`. Both asset coins (to burn) and BEAM coins (to pay fee) can be in this array.

`<--`
```json
{
    "jsonrpc":"2.0", 
    "id": 2,
    "result":
    {
        "txId" : "10c4b760c842433cb58339a0fafef3db"
    }
}
```
Returns transaction id or [error code](#Errors). 

## tx_asset_info

Available from v5.0 and can be used after Fork2.

Retrieve full info about any registered asset and save in a local database. If asset has been unregistered or has been never registered transaction would fail. After transaction is completed you can use [get_asset_info](#get_asset_info) to read/get asset info from the local database.

`-->`
```json
{
    "jsonrpc":"2.0", 
    "id": 2,
    "method": "tx_asset_info",
    "params": 
    {
        "asset_id": 1
    }
}
```

* `asset_id` asset id to retrieve info about. Can be used for any asset even if you don't own it.
* `txId` optional, provide your own transaction ID
* `asset_meta` obsolete and removed since v6.0

Asset info transaction is free, i.e. doesn't incur any fees.

`<--`
```json
{
    "jsonrpc":"2.0", 
    "id": 2,
    "result":
    {
        "txId" : "10c4b760c842433cb58339a0fafef3db"
    }
}
```
Returns transaction id or [error code](#Errors). 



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


   
 