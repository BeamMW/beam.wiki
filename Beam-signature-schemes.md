## Oracles
Oracles are objects used to generate challenges needed to construct/verify non-interactive proofs.

	oracle << exposed_data_1;
	oracle >> challenge_1;
	oracle >> challenge_2;
	oracle << exposed_data_2;
	oracle >> challenge_3;
	oracle >> challenge_4;
	// ...

## Schnorr's signature
We use Schnorr's signatures throughout the code. We prefer the form `[Public-Nonce, k]`, because it's batch-verifications compatible.
	
	In addition to the standard Schnorr's signature we use the following variations:
		1. Signatures within a specific context (transcript). Instead of signing a specific message the signature operates on the given Oracle, which means it signs a specific transcript.
		2. Generalized Schnorr's signatures, i.e. argument of knowledge of the commitment opening in terms of several generators.
		3. Schnorr's multi-signatures. For a number of signatures in terms of the same set of generators we use a scheme of the form [Public-Nonce, k1, k2, ..., kn]. That is, only a single Public-Nonce.
		For the verification n challenges are derived. The soundness of such a signature can be shown by the same "Extractor" technique used for standard Schnorr's signature for each secret key in reverse order.
		
		Worth to note: we also use the (3) in the context of a more complex transcript, where a complex proof proves, among other things, knowledge of various secret keys (such as Lelantus spend proof).
