```C++
struct FundsChange
{
	Amount m_Amount;
	AssetID m_Aid;
	uint8_t m_Consume;
};
```

Denotes the amount and the asset type that is supposed to be locked or released when the appropriate contract method is invoked. Used by the app shader as a parameter to `GenerateKernel` function.
* `m_Amount` - the amount
* `m_Aid` - asset ID. Set `0` for beams.
* `m_Consume`
   * non-zero if this amount is supposed to be spent by the user (i.e. locked by the contract)
   * `0` if this amount is supposed to be received by the user (i.e. released by the contract)
