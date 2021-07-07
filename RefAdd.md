# Env::RefAdd

```C++
uint8_t RefAdd(const ContractID& cid);
```
## Parameters
* **cid** : identifier of the contract we want to add a reference

## Output
* Returns 1 if successful, 0 if the contract doesn't exist

## Description
Adds explicit reference to the contract specified by **cid**
Can be called many times, the reference counter is increased appropriately


## Example 1