# Beam Fierce Fermion 6.0 Upgrade Guide for pools and exchanges

Beam Fierce Fermion 6.0 includes breaking Hard Fork that will be activated on height 1,280,00 (around 13th of June 2021). It is important to complete all upgrade before that date.

## What new in version 6.0 
1. Smart contracts. 
1. Confidential Assets support in wallet API
1. Minimal fee has changed. 
    * For the _regular_ transaction has been increased up to 100,000 Groth
    * For _offline_ and _max privacy_ transaction it became 1,100,000 Groth (+1,000,000 Groth for each shielded output)
1. Starting from 6.0 Beam address should be validated using the following regular expression:

    ```
    /[0-9a-zA-Z]{1,1000}/
    ```


## Upgrading the node and the wallet

> IMPORTANT

 Before starting the upgrade procedure it is highly recommended to stop the wallets and back up the wallet.db files.

***

1. Download the new binaries from [Beam Website](https://beam.mw/downloads) or build from [source](https://github.com/BeamMW/beam/tree/mainnet)
1. [Enable](https://github.com/BeamMW/beam/wiki/Adding-support-for-Beam-Confidential-Asset) CA support if needed







   
 