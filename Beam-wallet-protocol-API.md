Starting from v6.0 BEAM wallet supports API versioning. Please choose the corresponding API version in the list below to get available methods description.

* [version 6.0](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API-v6.0)
* [version 6.1](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API-v6.1)

Sections below apply to the all API versions above 6.0.

## General

Wallet API has the same structure as Node Stratum API protocol (JSON RPC 2.0 over TCP connection) and should have an online connection to the node. However it can work over HTTP using `--use_http=1` option. Send POST requests to `http://x.x.x.x:port/api/wallet` in this case.