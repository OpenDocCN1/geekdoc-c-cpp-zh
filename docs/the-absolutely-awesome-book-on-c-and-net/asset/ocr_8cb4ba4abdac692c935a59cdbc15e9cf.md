# Q9. What are strong-named assemblies and how do I create them?

Strong-named assemblies are digitally signed using a private strong name key. The signature is included in the assembly file along with the public key corresponding to the private key that was used for signing.

The mathematical concepts behind the public key cryptography ensure that anyone with the public key can verify the validity of the signature, i.e. make sure that the signed assembly hasn't changed since it was signed. To create a new signature for a modified file, access to the original private key is required.

Determining the private key solely based on its public key counterpart is computationally too demanding to make it feasible. This gives strong-named assemblies a unique identity which can be verified at runtime. Any assembly referencing a strong-named assembly also includes its public key token as a representation of the public key it was signed with. The verification is performed in two steps: