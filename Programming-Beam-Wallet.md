> The following document is still under construction and is subject to changes

## Key Differences of Mimblewimble Wallets

Since Beam is an implementation of the Mimblewimble protocol, it has all the nuances that are specific to this protocol and have a huge impact on the wallet architecture, making it very different in comparison to most existing cryptocurrencies. Such changes include:

1. Not all the information can be extracted from the blockchain. In fact, only the UTXOs are stored in the blockchain, hence all additional information regarding transactions, addresses etc... has to be locally stored in the wallet. 

2. Transaction is created interactively by both the sender and the receiver. Hence, a state machine and communication model is required between two wallets, a problem which does not exist in Bitcoin and most other cryprocurrencies where transaction can be created by a single wallet and immediately sent to the network. 

This means that Beam Wallet has several different responsibilities:

1. Storing and managing the list of Coins (UTXO set)
2. Storing and managing SBBS Addresses (described below) for communication between wallets
3. Allow wallet to wallet (W2W) communications and interactive creation of new transactions
4. Handle wallet to node (W2N) communications, send transactions to the node, request proofs for kernels and UTXOs and process blockchain updates and manage transaction and Coin state

Key Concepts

The following is the list of the key concepts used in the context of Beam Wallet

* **Seed Phrase** - this is the most secret key generated from the 12 word seed phrase. Using the seed phrase only it is always possible to reconstruct the entire UTXO set directly from the blockchain. In fact, this is the only information that can be extracted from the blockchain, all the other data including transaction history should be stored locally in the wallet.
* Transaction - In Mimblewimble transaction is created by both Sender and Receiver wallets and in its simplest form describes exchange of certain value between two (or more) participants. Unlike most other blockchains, transactions are actually meaningless in the context of the blockchain itself. They are however important in the context of the wallet
* Fly Client and 'Own' Node - Beam wallet has two key modes of operation one with 'own' (trusted) node and one with 'untrusted' node. Regardless whether local or remote, the 'own' node knows the 'owner key' which is generated from the seed phrase and is used to tag specific UTXOs that belong to the wallet. In this case the node is considered trusted and the information received from it is treated accordindly. In case of the untrusted node, Beam Wallet employ the protocol called ChainWork (an implementation of the FlyClient idea by Benedict Bunz) which implements compact and reliable way of validation the information sent by the Node. In Beam implementation FlyClient (located in project core) provides an abstraction for both options of communication with the node and hides implementation details from the Wallet
* Coin- internal representation of the single commitment for specific value. In reality, key id and value are stored and the actual blinding factors are generated each time. More detailed explanation on this structure is provided below

*KIDF - hierarchical key generator that allows to create new private and public keys from the master secret, generated from the seed_phrase and specific key index.

## Wallet Code Structure and High Level Architecture 

Beam Wallet has the following conceptual modules (located in the wallet folder)

* [core]()
* [database]()
* [transactions]()
* [wallet]()
* [wallet_client]()

The structure of the files and folders is currently being refactored to match the structure described above



