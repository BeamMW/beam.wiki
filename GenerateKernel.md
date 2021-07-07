# Env::GenerateKernel

```C++
void GenerateKernel(const ContractID* pCid , uint32_t iMethod ,
                    const void* pArg , uint32_t nArg , const FundsChange* pFunds , uint32_t nFunds ,
                    const SigRequest* pSig , uint32_t nSig , const char* szComment , uint32_t nCharge);
```
Generates kernel for which makes node to call method `iMethod` of contract with `pCid`

## Parameters
* `pCid` : pointer to contract ID
* `iMethod ` : method number to call
* `pArg` : pointer to arguments buffer
* `nArg` : length of the arguments buffer
* `pFunds` : 
* `nFunds` :
* `pSig`:
* `nSig`:
* `szComment`:
* `nCharge`:

## Return value
* none

## Notes
* none

## Example 

