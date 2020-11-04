# Motivation

Beam was initially based on MW protocol. Starting from HF2 we extended it with CA (confidential assets) and Lelantus-MW to address the linkability problem. With all those extensions Beam still operates according to the well-defined <u>fixed</u> logic.

There're so-called _scriptless scripts_, which means that in particular cases it's possible to emulate script behavior off-chain, and broadcast only the end-result to the network. However the variety of such cases is limited to things like aggregate signatures, atomic swaps, payment channels and etc.

To overcome those restrictions we decided to allow for programmable (custom) logic executed on-chain.

# Terminology
### Shader
The term shader comes from a 3D graphics. It means a custom program, as opposed to the pre-defined fixed function.

In Beam Shader is a program designed to run within the BVM (beam virtual machine), and implement the custom contract logic. It's executed in an isolated secure environment (a.k.a. sandbox). In addition to general-purpose computations, shaders may call support functions of the BVM, to access things outside its sandbox in a controlled way.

Shaders should have _public_ methods, which can be invoked either directly from a block/transaction, or another contract.

### Contract
Contract is a logical object, managed by the node, and operated by its shader. Once the contract is created, its shader can **not** be changed, Means the contract logic is guaranteed to remain constant.
The contract may do the following:
* Save/load its custom variables (access contract state)
* Lock/unlock funds.
* Create and manage assets
* Invoke public methods of other contracts
* Demand signatures for arbitrary public keys (more about this later)

# Contract life cycle

### Creation
The contract is created from 2 parameters:
* Shader (the bytecode)
* Constructor argument

A valid shader must have a _Constructor_ public method, which is invoked only once, during contract creation. If the constructor is executed successfully, the new contract is created in the Node's state.
The new contract has a unique ID which is calculated according to:

`ID := DeriveID[ Hash(Shader) | Constructor-Argument ].`

**Note**: Same shader may be used in different contracts, if they were created with different constructor arguments. Hence the Shader defines the contract _type_.
Since the Contract ID explicitly depends on the shader and contructor arguments, it can't be tampered with.

### Method invocation (arbitrary number of times).
Must provide the following:
* Contract ID
* Method number
* arbitrary arguments

For the invocation the Node locates the requested contract shader, and invokes its appropriate public method with the given argument.

# How and when contacts are invoked

Contracts are **passive**, means they can only be invoked directly. There's no background processing, auto-activation on specific events, timers, or etc. This is a deliberate design decision.

To work with contracts we added 2 additional kernel types: ContractCreate and ContractInvoke.
* ContractCreate contains the shader of the being-created contract, and its constructor arguments
* ContractInvoke has the target Contract ID, its public method number, and the appropriate arguments
  * Note: contract destruction is also invoked by ContractInvoke, with the appropriate method number
		
Since we preserve the MW principle (means there're no transactions per se), those kernels can come in a transaction in any combination, be mixed with other special kernels (CA and Lelantus-MW), and be complemented by arbitrary inputs and outputs, built by arbitrary number of users.
