## a.k.a. Laser Beam

# What is Lightning Network
As in traditional blockchains (btc-alike), in Beam lightning network two (or more) users lock some funds, and then effectively transfer them _offline_. This has the following advantages:
* Instant. No need to wait for transaction confirmation (after initial setup).
* No transaction fee.
* Hidden. The information about intermediate transactions is never broadcasted. The number of offline transactions, frequency and amounts are never revealed.

All the transfers are performed in the context of the so-called _Lightning channel_. Its lifetime consists of the following:
1. Channel Open

Users prepare and broadcast the transaction that consumes their inputs, and create a multi-signed output, which can be spent collectively.
At this point each user <u>already has a redeem transaction</u>, which can be used to get the funds back.

2. Offline funds transfers (arbitrary number of times).

Users agree on another partition of the locked funds, and generate newer redeem transactions, with appropriate amounts to each, which is effectively equivalent to the funds transfer.

<u>Older redeem transactions are compromised</u> (more about this later). Nothing is broadcasted to the network.

3. Channel close.

Each user at any moment can broadcast the most recent redeem transaction, to get the funds back.
All the users notice this, and the channel is considered closed.
In case the users cooperate and perform a "graceful" channel closure - it'd be faster, and with less fee (more about this later).
