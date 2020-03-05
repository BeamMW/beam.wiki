Swap API extends [Beam wallet protocol API](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API)

requires: configured swap settings in `wallet.db` (by CLI or UI)

## API

API will include the following methods:

- [swap_offers_list](#swap_offers_list)
- [swap_create_offer](#swap_create_offer)
- [swap_offer_status](#swap_offer_status)
- [swap_publish_offer](#swap_publish_offer)
- [swap_accept_offer](#swap_accept_offer)
- [swap_cancel_offer](#swap_cancel_offer)

## swap_offers_list
Get all swap offers with specified `status`, if `status` not specified return only `pending` offers.
If `filter` specified as `showAll`, return all known swap offers.

`-->`
```json
{
    "jsonrpc": "2.0",
    "id": 1236,
    "method": "swap_offers_list",
    "params": {}
}
```
`<--`
```json
{
  "id": 1236,
  "jsonrpc": "2.0",
  "result": [
    {
      "is_my_offer": false,
      "is_public": true,
      "receive_amount": 100000000,
      "receive_currency": "BTC",
      "send_amount": 1200000000,
      "send_currency": "BEAM",
      "status": 0,
      "status_string": "pending",
      "time_created": "2020.02.19 11:20:50",
      "time_expired": "2020.02.19 11:51:02",
      "token": "6xfTV5NF6JWbcZLupbhTHNEQqnGjHQEL5L5VsT4XhAkMw9GqTzMowAVQVhpUWSAvg8cqtfV1s6BKSa75zk8vCMK7mVP7xNjATJ2pPCNcu3U8UYz4rce4gRuTBuYNDbyY7zFEEzMZL2RKKjGCtEN2bpCif8GuGUekzRc8hiL",
      "tx_id": "f87b06cf752040cdaefbf99831bc3e80"
    }
  ]
}
```
`-->`
```json
{
    "jsonrpc": "2.0",
    "id": 1236,
    "method": "swap_offers_list",
    "params": {
        "filter" : "showAll"
    }
}
```
`<--`
```json
{
  "id": 1236,
  "jsonrpc": "2.0",
  "result": [
    {
      "is_my_offer": false,
      "is_public": true,
      "receive_amount": 100000000,
      "receive_currency": "BTC",
      "send_amount": 1200000000,
      "send_currency": "BEAM",
      "status": 0,
      "status_string": "pending",
      "time_created": "2020.02.19 11:20:50",
      "time_expired": "2020.02.19 11:52:45",
      "token": "6xfTV5NF6JWbcZLupbhTHNEQqnGjHQEL5L5VsT4XhAkMw9GqTzMowAVQVhpUWSAvg8cqtfV1s6BKSa75zk8vCMK7mVP7xNjATJ2pPCNcu3U8UYz4rce4gRuTBuYNDbyY7zFEEzMZL2RKKjGCtEN2bpCif8GuGUekzRc8hiL",
      "tx_id": "f87b06cf752040cdaefbf99831bc3e80"
    },
    {
      "receive_amount": 2500000000,
      "receive_currency": "BTC",
      "send_amount": 2500000000,
      "send_currency": "BEAM",
      "status": 2,
      "status_string": "completed",
      "time_created": "2020.02.18 17:26:56",
      "time_expired": "2020.02.18 18:08:45",
      "tx_id": "4bd57ab417cc4752b3281afdce2e816c"
    },
    {
      "receive_amount": 200000000,
      "receive_currency": "BTC",
      "send_amount": 200000000,
      "send_currency": "BEAM",
      "status": 2,
      "status_string": "completed",
      "time_created": "2020.02.18 17:15:59",
      "time_expired": "2020.02.18 18:00:45",
      "tx_id": "28d8c5606f4d4edc88007bd85f70da3f"
    }
  ]
}
```
`-->`
```json
{
    "jsonrpc": "2.0",
    "id": 1236,
    "method": "swap_offers_list",
    "params": {
        "filter" : {
            "status" : 2
        }
    }
}
```
`<--`
```json
{
  "id": 1236,
  "jsonrpc": "2.0",
  "result": [
    {
      "receive_amount": 2500000000,
      "receive_currency": "BTC",
      "send_amount": 2500000000,
      "send_currency": "BEAM",
      "status": 2,
      "status_string": "completed",
      "time_created": "2020.02.18 17:26:56",
      "time_expired": "2020.02.18 18:08:45",
      "tx_id": "4bd57ab417cc4752b3281afdce2e816c"
    },
    {
      "receive_amount": 200000000,
      "receive_currency": "BTC",
      "send_amount": 200000000,
      "send_currency": "BEAM",
      "status": 2,
      "status_string": "completed",
      "time_created": "2020.02.18 17:15:59",
      "time_expired": "2020.02.18 18:00:45",
      "tx_id": "28d8c5606f4d4edc88007bd85f70da3f"
    }
  ]
}
```

## swap_create_offer
Creates swap offer that can be published on a board or sent directly to other side

`-->`
```json
{
    "jsonrpc": "2.0",
    "id": 1236,
    "method": "swap_create_offer",
    "params": {
        "send_amount": 44000000000,
        "send_currency": "beam",
        "receive_amount": 2000000000,
        "receive_currency": "btc",
        "beam_fee": 100,
        "btc_fee_rate": 90000,
        "offer_expires": 30,
        "comment": "API"
    }
}
```
`<--`
```json
{
  "id": 1236,
  "jsonrpc": "2.0",
  "result": {
    "txId": "062757f5ea62448589d977aa05c5782f",
    "token": "TJeBeBjF48BdyxTDJg8gjogn9eDKQUx1Nm18iHPw53YoFipxKKkutNUV5AkVnFyLohpSrWsrnFNLGyBakVGY4Y2URdSQ52cDACHGDuHjYVpjMz8KN7q6rJrWGEXah2wJXHxrARYbAh7dTizdtQxaNVj34dfr8wKkfPFC7vmk"
  }
}
```

## swap_offer_status
Shows offer status

`-->`
```json
{
    "jsonrpc": "2.0",
    "id": 126,
    "method": "swap_offer_status",
    "params": {
        "token": "TJeBeBjF48BdyxTDJg8gjogn9eDKQUx1Nm18iHPw53YoFipxKKkutNUV5AkVnFyLohpSrWsrnFNLGyBakVGY4Y2URdSQ52cDACHGDuHjYVpjMz8KN7q6rJrWGEXah2wJXHxrARYbAh7dTizdtQxaNVj34dfr8wKkfPFC7vmk"
    }
}
```
`<--`
```json
{
  "id": 126,
  "jsonrpc": "2.0",
  "result": {
    "is_my_offer": true,
    "is_public": false,
    "receive_amount": 2000000000,
    "receive_currency": "BTC",
    "send_amount": 44000000000,
    "send_currency": "BEAM",
    "status": 0,
    "status_string": "pending",
    "time_created": "2020.02.19 11:29:19",
    "time_expired": "2020.02.19 12:01:05",
    "token": "TJeBeBjF48BdyxTDJg8gjogn9eDKQUx1Nm18iHPw53YoFipxKKkutNUV5AkVnFyLohpSrWsrnFNLGyBakVGY4Y2URdSQ52cDACHGDuHjYVpjMz8KN7q6rJrWGEXah2wJXHxrARYbAh7dTizdtQxaNVj34dfr8wKkfPFC7vmk",
    "tx_id": "062757f5ea62448589d977aa05c5782f"
  }
}
```

## swap_publish_offer
Publicates offer on a board

`-->`
```json
{
    "jsonrpc": "2.0",
    "id": 126,
    "method": "swap_publish_offer",
    "params": {
        "token": "TJeBeBjF48BdyxTDJg8gjogn9eDKQUx1Nm18iHPw53YoFipxKKkutNUV5AkVnFyLohpSrWsrnFNLGyBakVGY4Y2URdSQ52cDACHGDuHjYVpjMz8KN7q6rJrWGEXah2wJXHxrARYbAh7dTizdtQxaNVj34dfr8wKkfPFC7vmk"
    }
}
```
`<--`
```json
{
  "id": 126,
  "jsonrpc": "2.0",
  "result": {
    "is_my_offer": true,
    "is_public": true,
    "receive_amount": 2000000000,
    "receive_currency": "BTC",
    "send_amount": 44000000000,
    "send_currency": "BEAM",
    "status": 0,
    "status_string": "pending",
    "time_created": "2020.02.19 11:29:19",
    "time_expired": "2020.02.19 12:03:20",
    "token": "TJeBeBjF48BdyxTDJg8gjogn9eDKQUx1Nm18iHPw53YoFipxKKkutNUV5AkVnFyLohpSrWsrnFNLGyBakVGY4Y2URdSQ52cDACHGDuHjYVpjMz8KN7q6rJrWGEXah2wJXHxrARYbAh7dTizdtQxaNVj34dfr8wKkfPFC7vmk",
    "tx_id": "062757f5ea62448589d977aa05c5782f"
  }
}
```

## swap_accept_offer
Starts the swap offer published on a board or received directly from other side

`-->`
```json
{
    "jsonrpc": "2.0",
    "id": 1236,
    "method": "swap_accept_offer",
    "params": {
        "receive_amount": 100000000,
        "receive_currency": "btc",
        "send_amount": 1200000000,
        "send_currency": "beam",
        "beam_fee": 100,
        "btc_fee_rate": 90000,
        "comment": "API-accept",
        "token" : "6xfTV5NF6JWbcZLupbhTHNEQqnGjHQEL5L5VsT4XhAkMw9GqTzMowAVQVhpUWSAvg8cqtfV1s6BKSa75zk8vCMK7mVP7xNjATJ2pPCNcu3U8UYz4rce4gRuTBuYNDbyY7zFEEzMZL2RKKjGCtEN2bpCif8GuGUekzRc8hiL"
    }
}
```
`<--`
```json
{
  "id": 1236,
  "jsonrpc": "2.0",
  "result": {
    "receive_amount": 100000000,
    "receive_currency": "BTC",
    "send_amount": 1200000000,
    "send_currency": "BEAM",
    "status": 1,
    "status_string": "in progress",
    "time_created": "2020.02.19 11:20:50",
    "time_expired": "2020.02.19 12:06:45",
    "tx_id": "f87b06cf752040cdaefbf99831bc3e80"
  }
}
```

## swap_cancel_offer
Cancel swap offer

`-->`
```json
{
    "jsonrpc": "2.0",
    "id": 126,
    "method": "swap_cancel_offer",
    "params": {
        "token": "TJeBeBjF48BdyxTDJg8gjogn9eDKQUx1Nm18iHPw53YoFipxKKkutNUV5AkVnFyLohpSrWsrnFNLGyBakVGY4Y2URdSQ52cDACHGDuHjYVpjMz8KN7q6rJrWGEXah2wJXHxrARYbAh7dTizdtQxaNVj34dfr8wKkfPFC7vmk"
    }
}
```
`<--`
```json
{
  "id": 126,
  "jsonrpc": "2.0",
  "result": {
    "receive_amount": 2000000000,
    "receive_currency": "BTC",
    "send_amount": 44000000000,
    "send_currency": "BEAM",
    "status": 3,
    "status_string": "canceled",
    "time_created": "2020.02.19 11:29:19",
    "time_expired": "2020.02.19 12:09:26",
    "tx_id": "062757f5ea62448589d977aa05c5782f"
  }
}
```
### Swap offers statuses description
```
Pending (0)     - waiting for someone accept your offer, or waiting when you accept offer
InProgress (1)  - to indicate that swap transaction in progress, you should stay online
Completed (2)   - a swap transaction is completed
Canceled (3)    - "Cancelled" (by You)
Expired(4)      - offer lifetime expired
Failed (5)      - failed for some reason
```