This page describes our most recent system design, which will be activated on Fork2. It includes CA (confidential assets), Lelantus-MW, as well as will enable adding more features in the future.

Those are the key features:
* CA support
    * each UTXO may optionally have a blinded asset tag (similar to the Elements design by A.Poelstra).
    * There's a proof of validity of the asset tag. It's based on the 1-out-of-many Sigma protocol (by Jens Groth).
* Shielded pool (a.k.a. Lelantus-MW)
    * CA support for shielded operations too
* The system design is heterogeneous in nature:
    * All kernels carry an excess blinding factors, and (optionally) extra validation rules (height lock, relative lock, etc.)
    * Some kernels may control subsystems:
        * Asset control (creation, emission).
        * Shielded operations (mint, spend).
    * Those kernels, in addition to contributing to the balance, will have side effects as well.

# Confidential assets support
Note: this design is very different from the older preliminary design (which was never enabled on the mainnet).

In MW it's possible to encode UTXOs of different kinds (asset types) by using different NUMS (nothing-up-my-sleeve) generators.

We identify each asset by `AssetID`, which is a 32-bit integer. For each asset there's an appropriate NUMS generator, which is generated deterministically from the `AssetID` (via hashing).

However to conceal the asset type, the UTXO