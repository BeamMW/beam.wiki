To implement trustless bridges between Beam and other blockchains there's a need to verify the headers of the appropriate blockchains in the contract. For a PoW-based blockchain there's a need to verify the appropriate header PoW.

Ethereum mined according to Ethash PoW algorithm. Turns out not only mining, but even the verification of Ethash is a complex task for a contract.

# Ethash

Ethash is designed to be memory-hard. Its hi-level design:
* Mining parameters (a.k.a. _Epoch_) are changed each 30K blocks (roughly 5.2 days)
* For the current _Epoch_ a _Cache_ is generated, which as a pseudo-random opaque data set.
  * Its size is gradually increased with each _Epoch_, as of today its size is roughly **70MB**.
  * The cache generation is deliberately complex. Each element depends on the previous (so that it can't be parallelized), and CPU-intensive hash function is used.
  * As for today it takes **several seconds** to calculate on a typical desktop machine.
* There is a much larger _Dataset_ that can be calculated from the cache.
  * As for today the cache size is roughly **4GB**
  * Each element calculation is deliberately complex. Involves CPU-intensive hash functions, and pseudo-random access of cache.
  * Elements however are independent

The PoW puzzle is to find a _nonce_, from which a 64-element-long pseudo-random path is derived (so-called _DAG_), whose last element together with the _nonce_ reaches the difficulty target. It is assumed that effective miner should have the _Dataset_ in memory, and probe different pseudo-random DAGs until the needed difficulty target is reached. To verify the PoW only the cache is needed. The chosen DAG elements can effectively be calculated from the cache (since they are independent).

So that, unlike most of the other blockchains, Ethash verification demands significant memory. Once the cache is prepared, the PoW verification is reasonably fast, but still may be considerable if many headers should be verified at once.

For native Ethereum clients this is not a problem. Normally they interpret blocks/headers sequentially (perhaps with slight reorgs), so that the cache can be generated once and kept in memory for ~5 days. The complexity of verification of a header (tens of milliseconds) is also acceptable.
