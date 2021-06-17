The following is a design of a trading system, which aims to achieve 2 goals:
1. Front-running protection.
1. Provide faster confirmation time.

It consists of 2 parts that should be implemented:
* Layer-1 (contract)
* Layer-2 (node/miner)

## Layer-1

The idea is to enforce strict transaction ordering. The transaction that relies on specific states of the contracts invoked, should only be included at the intended position. Should not be possible to include if other transaction that may have relevant effects is included in front of it.

This is achieved by a special synchronization contract, named `Semaphore`, designed to be invoked by other contracts. Its state consists of a single hash value, which effectively denotes the current state of the trading system. When a contract that operates in such a synchronized manner is invoked - it in turn invokes the `Semaphore` contract, which does the following:
1. Verifies that its current state is indeed what it should be.
1. Mutates its state w.r.t. the caller contract, and the details (parameters) of its invocation.

That is, a pseudo code of the `Semaphore` looks like this:
```C++
void OnSynchronize(Hash initialValue, int iMethod, Blob params)
{
    Hash currentValue = LoadState();
    if (currentValue != initialValue)
        Halt(); // order violation!

    HashCalculator calc;
    calc
        << initialValue
        << get_CallerContractCid()
        << iMethod
        << params;

    calc >> currentValue;
    SaveState(currentValue);
}
```