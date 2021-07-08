# Common functions (for both Contract and App shaders)

## General
* [Halt](Halt)
* [get_Height](get_Height)
* [get_HdrInfo](get_HdrInfo)
* [get_HdrFull](get_HdrFull)
* [get_RulesCfg](get_RulesCfg)

## Raw memory utility functions

* [Memcpy](Memcpy)
* [Memset](Memset)
* [Memcmp](Memcmp)
* [Memis0](Memis0)
* [Strlen](Strlen)
* [Strcmp](Strcmp)

## Memory allocation
	
* [StackAlloc](StackAlloc)
* [StackFree](StackFree)
* [Heap_Alloc](Heap_Alloc)
* [Heap_Free](Heap_Free)

## Hash functions:

* [HashCreateSha256](HashCreateSha256)
* [HashCreateBlake2b](HashCreateBlake2b)
* [HashCreateKeccak](HashCreateKeccak)
* [HashWrite](HashWrite)
* [HashGetValue](HashGetValue)
* [HashFree](HashFree)
* [VerifyBeamHashIII](VerifyBeamHashIII)

## secp256k1 (elliptic curve cryptography) functions:
* [Secp_Scalar_alloc](Secp_Scalar_alloc)
* [Secp_Scalar_free](Secp_Scalar_free)
* [Secp_Scalar_import](Secp_Scalar_import)
* [Secp_Scalar_export](Secp_Scalar_export)
* [Secp_Scalar_neg](Secp_Scalar_neg)
* [Secp_Scalar_add](Secp_Scalar_add)
* [Secp_Scalar_mul](Secp_Scalar_mul)
* [Secp_Scalar_inv](Secp_Scalar_inv)
* [Secp_Scalar_set](Secp_Scalar_set)
* [Secp_Point_alloc](Secp_Point_alloc)
* [Secp_Point_free](Secp_Point_free)
* [Secp_Point_Import](Secp_Point_Import)
* [Secp_Point_Export](Secp_Point_Export)
* [Secp_Point_neg](Secp_Point_neg)
* [Secp_Point_add](Secp_Point_add)
* [Secp_Point_mul](Secp_Point_mul)
* [Secp_Point_IsZero](Secp_Point_IsZero)
* [Secp_Point_mul_G](Secp_Point_mul_G)
* [Secp_Point_mul_J](Secp_Point_mul_J)
* [Secp_Point_mul_H](Secp_Point_mul_H)
```C++
Secp_scalar* Secp_Scalar_alloc();
    // Allocates the scalar object and initializes it to 0. Returns its handle (opaque pointer), or null if maximum simultaneous scalar objects count is exceeded.
			
void Secp_Scalar_free(Secp_scalar&);
    // Frees the previously allocated scalar object.

uint8_t Secp_Scalar_import(Secp_scalar& s, const Secp_scalar_data& data);
    // Sets the scalar object to the specified value. If the specified value is invalid (not less than the group order) - its valid is normalized (group order is subtracted).
    // Returns 1 if the normalization was not necessary, 0 otherwise.

void Secp_Scalar_export(const Secp_scalar& s, Secp_scalar_data& data);
    // Exports the scalar object value
		
void Secp_Scalar_neg(Secp_scalar& dst, const Secp_scalar& src);
    // Negation: sets dst = -src;
    // dst, src don't have to be distinct
			
void Secp_Scalar_add(Secp_scalar& dst, const Secp_scalar& a, const Secp_scalar& b);
    // Addition: sets dst = a + b;
    // dst, a, b don't have to be distinct
		
void Secp_Scalar_mul(Secp_scalar& dst, const Secp_scalar& a, const Secp_scalar& b);
    // Multiplication: sets dst = a * b;
    // dst, a, b don't have to be distinct
		
void Secp_Scalar_inv(Secp_scalar& dst, const Secp_scalar& src);
    // Invertion: sets dst = src^-1;
    // dst, src don't have to be distinct
    // if src == 0, then dst == 0. Otherwise src * dst == 1;
			
void Secp_Scalar_set(Secp_scalar& dst, uint64_t val);
    // Sets dst to the given 64-bit value
			
Secp_point* Secp_Point_alloc();
    // Allocates the scalar object and initializes it to 0 (a.k.a. point at infinity). Returns its handle (opaque pointer), or null if maximum simultaneous point objects count is exceeded.
			
void Secp_Point_free(Secp_point& p);
    // Frees the previously allocated point object.
		
uint8_t Secp_Point_Import(Secp_point& p, const PubKey& pk);
    // Sets the point object to the specified value, given in a 'compact' form (X-coordinate and a flag for Y).
    // If the import is unsuccessful the point is set to 0.
    // Returns 1 if the import was successful, 0 otherwise.
    // Note: if pk is zeroed - it's considered a valid 0 point, and the return value is 1 (i.e. successfully imported zero point).
		
void Secp_Point_Export(const Secp_point& p, PubKey& pk);
    // Exports the point value to the compact form.
    // If the point value is 0 - the pk is zeroed.
			
void Secp_Point_neg(Secp_point& dst, const Secp_point& src);
    // Negation: sets dst = -src;
    // dst, src don't have to be distinct
			
void Secp_Point_add(Secp_point& dst, const Secp_point& a, const Secp_point& b);
    // Addition: sets dst = a + b;
    // dst, a, b don't have to be distinct
			
void Secp_Point_mul(Secp_point& dst, const Secp_point& p, const Secp_scalar& s);
    // Multiplication by a scalar: sets dst = b * s;
    // dst, p don't have to be distinct
			
uint8_t Secp_Point_IsZero(const Secp_point& p);
    // Returns 1 if p is zero, 0 otherwise
		
void Secp_Point_mul_G(Secp_point& dst, const Secp_scalar& s);
    // Sets dst = G * s
    // whereas G is the standard G-generator (used for blinding factor)
			
void Secp_Point_mul_J(Secp_point& dst, const Secp_scalar& s);
    // Sets dst = J * s
    // whereas J is the standard J-generator (used for the shielded output serial number)

void Secp_Point_mul_H(Secp_point& dst, const Secp_scalar& s, AssetID aid);
    // Sets dst = H[aid] * s
    // whereas H[aid] is the generator used for asset type denoted by aid.
```

# Contract-only functions

## General
* [LoadVar](LoadVar) 
* [SaveVar](SaveVar)
* [EmitLog](EmitLog)

## Cross-contract
* [CallFar](CallFar)
* [get_CallDepth](get_CallDepth)
* [get_CallerCid](get_CallerCid)
* [RefAdd](RefAdd)
* [RefRelease](RefRelease)

## Funds and signature management
* [AddSig](AddSig)
* [FundsLock](FundsLock)
* [FundsUnlock](FundsUnlock)

## Asset management
* [AssetCreate](AssetCreate)
* [AssetEmit](AssetEmit)
* [AssetDestroy](AssetDestroy)


# Application-only functions

## Variable management
* [Vars_Enum](Vars_Enum)
* [Vars_MoveNext](Vars_MoveNext)
* [Vars_Close](Vars_Close)
* [VarGetProof](VarGetProof)
## Log management
* [Logs_Enum](Logs_Enum)
* [Logs_MoveNext](Logs_MoveNext)
* [Logs_Close](Logs_Close)
* [LogGetProof](LogGetProof)
## Key management
* [DerivePk](DerivePk)
## Application JSON response
* [DocAddGroup](DocAddGroup)
* [DocCloseGroup](DocCloseGroup)
* [DocAddText](DocAddText)
* [DocAddNum32](DocAddNum32)
* [DocAddNum64](DocAddNum64)
* [DocAddArray](DocAddArray)
* [DocCloseArray](DocCloseArray)
* [DocAddBlob](DocAddBlob)
* [DocGetText](DocGetText)
* [DocGetNum32](DocGetNum32)
* [DocGetNum64](DocGetNum64)
* [DocGetBlob](DocGetBlob)
## Transaction management
* [GenerateKernel](GenerateKernel)