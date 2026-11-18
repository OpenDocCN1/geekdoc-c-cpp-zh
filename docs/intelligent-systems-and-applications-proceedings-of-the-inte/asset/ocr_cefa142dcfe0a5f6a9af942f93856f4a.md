2. Parse \(\tilde{DK} = (\tilde{D}_{l,op}|_{x_l \in OP} || y_l)\),
CPABE.Decrypt(\(pk^{CPABE}, C, \tilde{DK}\)) = \(\left\{ \begin{array}{ll} M, & x > y \\ \perp, & \text{otherwise.} \end{array} \right.\)

# 5 Security and Performance Analysis

In this section, we present the security and performance analysis of our design.

# 5.1 Security Analysis

The security of our design is based on the underlying HVE scheme and CPABE scheme. We introduce two changes without affecting the underlying algorithms. First, we introduce a new encoding of the vectors in the HVE scheme to efficiently represent a keyword and a predicate. Second, we hide the magnitude information of HVE ciphertexts and tokens by randomly permuting the keyword space through pseudo-random permutation (PRP) function. The (unchanged) CPABE scheme enforces the access control by designing a comparator of certain magnitude relation (as a decryption policy). In summary, our proposed scheme is as secure as the underlying HVE and CPABE with extra security for the magnitude relations among HVE tokens or ciphertexts through PRP function.

# 5.2 Performance Analysis

The HVE scheme [16] (without the functionality of access control) serves as the comparison basis. Let \(l \in [0, b^n)\) from a keyword space of size \(b^n\), where \(b\) is the base and \(n\) is an integer. Table 1 presents a great performance improvement for Encrypt by balancing the computation with TokenGen and Query. The dominant operation of Encrypt and TokenGen is the scalar multiplication in the elliptic curve, while that of Query is the bilinear pairing function embedded in the elliptic curve. Though BW-HVE scheme is efficient in token generation and query, the linear overhead \(b^n\) for encryption is far from practical if the key space is of size over 60. Therefore, our construction provides a balanced and practical overheads in encryption, token generation and query algorithms.

# Table 1. Computation Complexity

| | BW-HVE [16] | Our Scheme | Dominant Operation |
|---|---|---|---|
| Encrypt | \(O(b^c)\) | \(O(b * n)\) | ECC scalar multiplication |
| TokenGen | \(O(1)\) | \(O(n)\) | ECC scalar multiplication |
| Query | \(O(1)\) | \(O(n)\) | Bilinear pairing function |

Table 2 demonstrates the size of ciphertext and token in both designs, where \(b\) is the base and \(n\) is an integer. The keyword space is of size \(b^n\). There is a tradeoff between the size of a ciphertext and a token in our construction, which is