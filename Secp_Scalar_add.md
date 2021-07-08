# Env::Secp_Scalar_add

```C++
void Secp_Scalar_add(Secp_scalar& dst , const Secp_scalar& a , const Secp_scalar& b);
```
Addition: sets `dst = a + b;`
    // dst, a, b don't have to be distinct

## Parameters
* `dst ` : destination scalar object handle (opaque pointer), the result is stored here
* `a` : left hand scalar operand
* `b` : right hand scalar operand

## Return value
* none

## Notes
* `dst`, `a` and `b` don't have to be distinct

## Example 