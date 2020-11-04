## Motivation

Beam was initially based on MW protocol. Starting from HF2 we extended it with CA (confidential assets) and Lelantus-MW to address the linkability problem. With all those extensions Beam still operates according to the well-defined <u>fixed</u> logic.

There're so-called _scriptless scripts_, which means that in particular cases it's possible to emulate script behavior off-chain, and broadcast only the end-result to the network. However the variety of such cases is limited to things like aggregate signatures, atomic swaps, payment channels and etc.

To overcome those restrictions we decided to allow for programmable (custom) logic executed on-chain.

## Terminology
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
