network user. For more details about PKI, interested readers are invited to consult the following books: [6], [7], and [8].

We next present the first public-key scheme: the Diffie and Hellman (DH) key exchange algorithm [9] (Section 12.1.3). Then, we review the Rivest, Shamir, and Adleman (RSA) algorithms [10] (Section 12.1.4). DH and RSA cryptosystems are based on the theory of multiplicative groups and on integer factorization into a product of primes, respectively. Finally, we describe the elliptic curve cryptography (ECC) [11] that relies on an additive group of points of an elliptic curve (Section 12.1.5).

# 12.1.3 Diffie-Hellman (DH) Algorithms

Diffie and Hellman [9] proposed in 1976 a mechanism to share a secret key between two parties, Alice (A) and Bob (B). The public elements provided to each party are the prime P and a generator g of Zp. Alice and Bob generate their public elements KA = g^a and KB = g^b and from their secret private keys a and b, which are randomly selected in Zp-1. The DH steps are the following:

+   - Alice -> Bob: {IDA, KA}: Alice starts the key computation by sending to Bob her public key KA with her identity IDA. Upon receiving this message, Bob computes the shared key KAB such that KAB = (KA)^b = g^(ab). Then, Bob responds to Alice with his own public key KB = g^b.

+   - Bob -> Alice: {IDB, KB}: Upon receiving this message, Alice computes the shared key KAB = (g^b)^a.

The DH weakness is the man in the middle (MIM) attack. That is, Eve creates a shared secret with Alice and Bob by impersonating as Bob from one side and as Alice from the other side. However, the MIM attack can be easily removed by making Alice and Bob sign their chosen public elements.

The DH security is based on the definition of the following mathematical problems:

+   - The Diffie-Hellman problem (DHP) consists of recovering the secret key k = g^(ab) mod[p] given the prime p, the generator g of Zp, g^a mod[p] and g^b mod[p].