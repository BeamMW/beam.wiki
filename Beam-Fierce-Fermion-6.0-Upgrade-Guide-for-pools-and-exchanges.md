# Beam Fierce Fermion 6.0 Upgrade Guide for pools and exchanges
## Confidential Assets

Confidential Assets (CA) are tokens mint on the Beam blockchain. Beam supports Confidential Assets since hard fork 2, but this feature had limited ability to be used in real life applications. Starting from the version 6.0 Beam Wallet adds ability to create smart contracts which make CA more usable and very important feature in Beam infrastructure. We already have [API](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API#assets-support) to work with CA, but it was disabled by default. If you wish to accept and create transactions with CA you should enable this feature in the wallet API and update your codebase to handle CA correctly. 

## New transaction types

New types of transaction are available in the wallet API:
* Maximum privacy transaction
* Offline transaction

In order to receive these transactions there are no need to make any changes, but if you want to send them you have to explicitly enable them in the wallet, and distinguish new address types.

## New address types

We introduced new address types in CLI and Desktop wallet version 5.0, now they are available in API. We highly recommend to use these new addresses, this should bring better user experience both for sending and receiving, but for backward compatibility we preserved old address type.
The difference between new addresses and old are the following
* new addresses are `base58` encoded and have relatively long, old addresses are `hex` encoded and have length 64-67 characters
* new addresses can hold additional data for transaction, this allows us to make new type of transactions mentioned before and add more when it will be needed


## Updating wallet API
### Download new binaries of the wallet API.


### Enable CA support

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

### Enable new types of transaction
* run new binary with `--enable_lelantus`. With this flag your wallet is able to send UTXO via shielded pool.

    ```
        ./wallet-api --enable_lelantus -n <node address>
    ```

### Newer address type support
* Update address verification. Now, `validate_address` method return additional info about address:

    `<--`
    ```json
    {
        "jsonrpc":"2.0", 
        "id": 1,
        "result" : 
        {
            "is_valid" : true,
            "is_mine" : false,
            "type": "offline",  // <---------- NEW
            "payments": 3       // <---------- NEW
        }
    }
    ```

    * `type` the type of address, possible values are
        * `regular` - regular old-style `hex` encoded address, default
      * `offline` - new-style `base58` encoded address for _offline_ transaction, could be used several times, it has no strong guaranties for privacy
      * `max_privacy` - new-style `base58` encoded address for _maximum privacy_ transaction, could be used once
      * `public_offline` - new-style `base58` encoded address for _offline_ transaction, it's constant, it provided less privacy, you could publish it, designed for donations
      * `regular_new` - new-style `base58` encoded address for regular mimblewimble transaction

    * `payments` - the number of payments left in case of `offline` address

If you don't want to support newer type of transactions you could simply allow `regular` addresses.


* regex for the newer address is:
    ```
    /[0-9a-zA-Z]{1,1000}/
    ```
it allows both old-style and new-style addresses.
* in order to generate new-style address pass `"type"` parameter to `create_address` method

    `-->`
    ```json
    {
        "jsonrpc" : "2.0", 
        "id" : 1,
        "method" : "create_address", 
        "params" :
        {
            "type": "max_privacy",  // <----- NEW
            "expiration" : "auto",
            "comment" : "John Smith"
        }
    }
    ```
The values for `"type"` parameter are the same as described earlier. If you don't specify `"type"` `"regular"` is used by default to keep backward compatibility.




   
 