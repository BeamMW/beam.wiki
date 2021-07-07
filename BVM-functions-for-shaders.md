# Common functions (for both Contract and App shaders)

## General

```C++
void Halt();
    // explicitly stop shader execution. Does not return.

Height get_Height();
    // Returns the current blockchain height (genesis block height is 1)

void get_HdrInfo(BlockHeader::Info& hdr);
    // Must set hdr.m_Height before invocation. Will Halt() if the specified height is invalid.
    // Fills the structure with the appropriate header info.
		
void get_HdrFull(BlockHeader::Full& hdr);
    // Must set hdr.m_Height before invocation. Will Halt() if the specified height is invalid.
    // Fills the structure with the appropriate header info.

Height get_RulesCfg(Height h, HashValue& res);
    // Sets res to the Rules hash used for the specified blockchain height, according to the consensus parameters
    // h may be arbitrary (i.e. can indicate future height)
    // Returns the minimum height to which those Rules apply, i.e. height of the beginning of the Fork to which the specified h belongs. (retval <= h)
```
## Raw memory utility functions

```C++
void* Memcpy(void* pDst, const void* pSrc, uint32_t, size);
    // (equivalent of standard memmove)
			
void* Memset(void* pDst, uint8_t val, uint32_t size);
    // (equivalent of standard memset)
			
int32_t Memcmp(const void* p1, const void* p2, uint32_t size);
    // (equivalent of standard memcmp)
		
uint8_t Memis0(const void* p, uint32_t size);
    // Returns 1 if the specified memory region is entirely set to 0. Returns 0 otherwise
			
uint32_t Strlen(const char* sz);
    // (equivalent of standard strlen)
		
int32_t Strcmp(const char* sz1, const char* sz2);
    // (equivalent of standard strcmp)
```

## Memory allocation
	
```C++
void* StackAlloc(uint32_t size);
    // (equivalent of standard alloca)
    // Allocates the specified size on the stack, and returns the pointer to allocated region.
    // Halt() if can't allocate.
			
void StackFree(uint32_t size);
    // Frees the stack memory allocated previously by StackAlloc.
    // Not necessarily to call, the extra stack is freed automatically on function return.
    // If invalid size is specified - stack corruption or Halt() may occur
		
void* Heap_Alloc(uint32_t size);
    // Allocates the specified size on heap, and returns its pointer if allocation is successful. Returns null otherwise (if no more heap available)
    // size == 0 is a valid allocation size as well.
			
void Heap_Free(void* pPtr);
    // Frees the memory allocated previously on heap. Halt() if the specified pointer is incorrect (i.e. was not returned by Heap_Alloc).
    // null is NOT a valid parameter
```

## Hash functions:

```C++
HashObj* HashCreateSha256();
    // Allocates the SHA256 hash processor. Returns its handle (opaque pointer), or null if maximum simultaneous hash objects count is exceeded.

HashObj* HashCreateBlake2b(const void* pPersonal, uint32_t nPersonal, uint32_t nResultSize);
    // Allocates the Blake-2B hash processor. Returns its handle (opaque pointer), or null if maximum simultaneous hash objects count is exceeded.
    // pPersonal, nPersonal - the hash personalization (opaque buffer)
    // nResultSize - the expected hash result size

HashObj* HashCreateKeccak256();
    // Allocates the Keccak-256 hash processor. Returns its handle (opaque pointer), or null if maximum simultaneous hash objects count is exceeded.

void HashFree(HashObj* pHash);
    // Frees previously allocated hash processor. Halt() if specified handle is invalid. null is NOT a valid parameter.

void HashWrite(HashObj* pHash, const void* p, uint32_t size);
    // Add data to the hash processor referenced by the handle. Halt() if parameters are invalid.

void HashGetValue(HashObj* pHash, void* pDst, uint32_t size);
    // Read the resulting hash value calculated by the hash processor referenced by the handle.
    // If the actual hash result is longer than size - it's truncated
    // If the actual hash result is shorter than size - the remaining part of the result is zeroed
    //			
    // The hash object is left 'intact'. Means - it's possible to add more data and get updated hash result.

uint8_t VerifyBeamHashIII(const void* pInp, uint32_t nInp, const void* pNonce, uint32_t nNonce, const void* pSol, uint32_t nSol);
    // Verifies the BeamHashIII solution for the specified input. Returns 1 if the solution is valid, 0 otherwise.
```

## secp256k1 (elliptic curve cryptography) functions:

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
* [LoadVar](LoadVar)
* [SaveVar](SaveVar)
* [EmitLog](EmitLog)
* [CallFar](CallFar)
* [get_CallDepth](get_CallDepth)
* [get_CallerCid](get_CallerCid)
* [AddSig](AddSig)
* [FundsLock](FundsLock)
* [FundsUnlock](FundsUnlock)
* [RefAdd](RefAdd)
* [RefRelease](RefRelease)
* [AssetCreate](AssetCreate)
* [AssetEmit](AssetEmit)
* [AssetDestroy](AssetDestroy)

## General
```C++
uint32_t SaveVar(const void* pKey, uint32_t nKey, const void* pVal, uint32_t nVal, uint8_t nType);
    // Save the new value of the variable denoted by {nType, [pKey, nKey]}
    // if nVal is zero then the variable is deleted
    // Will Halt() if either variable key or value is invalid (too long).
    // Returns the previous size of the value of the variable, or 0 if there was no such a variable
    //
    // Set nType to KeyTag::Internal for normal variables, or KeyTag::InternalStealth for 'hidden' (those are not stored in MMR).
    // other variable types are not allowed read-only.

uint32_t LoadVar(const void* pKey, uint32_t nKey, void* pVal, uint32_t nVal, uint8_t bStealth);
    // Load the value of the contract variable denoted by {nType, [pKey, nKey]} into buffer pointed to by pVal.
    // If the value is larger than nVal - it's truncated.
    // Returns the actual (non-truncated) value size. Returns 0 if such a variable doesn't exist.
    //
    // nType can be anything. Means - the contract can read the auxiliary variables (such as total locked funds) that BVM uses for it.
```

## Cross-contract
* [RefAdd](RefAdd)
```C++
void CallFar(const ContractID& cid, uint32_t iMethod, void* pArgs);
    // Call the contract specified by cid. Invoke method iMethod with arguments specified by pArgs
    // The pArgs must be a valid pointer to stack memory (heap or code segments are not allowed). Will Halt() otherwise.
    //
    // Note: the execution of the callee has full access to the stack and heap memory. Call only trusted contracts

uint32_t get_CallDepth();
    // Returns the current number of contracts in the call chain. (1 if this contract was invoked directly from a block/transaction)

void get_CallerCid(uint32_t iCaller, ContractID& cid);
    // Sets cid to the callee contract ID at the depth specified by iCaller
    // Set iCaller==0 to get the current contract ID
    // will Halt() if iCaller is invalid

uint8_t RefAdd(const ContractID& cid);
    // Adds explicit reference to the contract specified by cid
    // Returns 1 if successful, 0 if the contract doesn't exist
    // Can be called many times, the reference counter is increased appropriately

uint8_t RefRelease(const ContractID& cid);
    // Releases explicit reference to the contract specified by cid
    // Will Halt() if there was no reference
```

## Funds and signature management

```C++
void AddSig(const PubKey& pubKey);
    // Adds the specified public key to the list of signatures mandatory for the current transaction kernel.

void FundsLock(AssetID aid, Amount amount);
    // Locks the specified amount of asset specified by aid from the current transaction.

void FundsUnlock(AssetID aid, Amount amount);
    // Unlocks the specified amount of asset specified by aid to the current transaction.
    // Will Halt() if the contract doesn't currently have sufficient amount of this asset locked.
```

## Asset management
```C++
AssetID AssetCreate(const void* pMeta, uint32_t nMeta);
    // Creates a new asset type withe metadata specified by [pMeta, nMeta]
    // Returns the resulting asset ID if successful. Returns 0 otherwise.
    // Will fail in case of duplication (if this contract already created asset with this exact metadata)

uint8_t AssetDestroy(AssetID aid);
    // Destroys the asset type specified by aid.
    // Will Halt() if asset specified by aid was not created by this contract
    // Returns 1 if successful, 0 otherwise.
    // Will fail if the asset can't be destroyed (not fully burned, lock time didn't elapse, etc.)

uint8_t AssetEmit(AssetID aid, Amount amount, uint8_t bEmit);
    // Emit or burn the specified amount of the specified asset type
    // Will Halt() if asset specified by aid was not created by this contract
    // Returns 1 if successful, 0 otherwise.
    // Will fail in case of overflow (i.e. attempt to burn more than was emitted)
    //
    // Note: The emitted/burned asset is NOT automatically added/subtracted to/from the current transaction. It's only locked/unlocked to the current contract.
    // To move it to the current transaction call FundsLock() / FundsUnlock() explicitly.
```
# Application-only functions