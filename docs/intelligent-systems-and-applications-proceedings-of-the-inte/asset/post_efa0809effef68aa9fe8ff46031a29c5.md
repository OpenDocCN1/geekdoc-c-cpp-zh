
## 5 Analysis

In section 5.1, we show the correctness of our schemes. Taking the security requirements into account, we only discuss the non-anonymous way in section 5.2 due to the trustiness assumption in the anonymous way. Finally, we give the performance evaluation in section 5.3.

### 5.1 Correctness

The correctness of our schemes is described as follows.

```
For the UKeyGenP algorithm,
\hat{e}(X_i, P) = \hat{e}(W_i + H(V_i||id_i)Y_{CA}, P)
= \hat{e}(N_i Y_{CA} + (H_2(Y_i||id_i) - 1)X_{CA}Y_i + H(V_i||id_i)Y_{CA}, P)
= \hat{e}(n_i P + H(V_i||id_i)P + (H_2(Y_i||id_i) - 1)Y_i, Y_{CA})
= \hat{e}(Y_i + (H_2(Y_i||id_i) - 1)Y_i, Y_{CA})
= \hat{e}(Y_i, Y_{CA})^{H_2(Y_i||id_i)}
```

```
For the DelVerify algorithm,
\hat{e}(\sigma, P) = \hat{e}(X_{A'}, P)^{H_2(m_w||ID')} \cdot \hat{e}(U Y_{CA}, P)
= \hat{e}(Y_{CA}, Y_{CA})^{H_2(m_w||ID')} \cdot H_2(Y_{A'}||id_{A'}) \cdot \hat{e}(U, Y_{CA})
```

```
For the VerMR algorithm,
If flag = A
m = r \cdot H_3(\hat{e}(d_{ID_A}, P))
= r \cdot H_3(\hat{e}(S.P, \hat{e}(a, P)^r))
= r \cdot H_3(\hat{e}(S.P) \cdot \hat{e}(U, Y_{CA})^r \cdot \hat{e}(Y_{A'}, Y_{CA})^{r \cdot H_2(m_w||ID')} \cdot H_2(Y_{A'}||id_{A'})) (mod q)
If flag = N
m = r \cdot H_3(\hat{e}(d_{Y_{CA}}, P))
= r \cdot H_3(\hat{e}(S.P), \hat{e}(H_2(m_w||U)X_P + aP, P)^r)
= r \cdot H_3(\hat{e}(S.P) \cdot \hat{e}(U, Y_{CA})^r \cdot \hat{e}(Y_{A'}, Y_{CA})^{r \cdot H_2(m_w||ID')} \cdot H_2(Y_{A'}||id_{A'}))
\cdot \hat{e}(Y_P, Y_{CA})^{r \cdot H_2(m_w||ID')} \cdot H_2(Y_P||id_P)) (mod q)
```

```
For the VerAP algorithm,
If flag = A
\hat{e}(S, P) = \hat{e}(d_{Y_{CA}}, P) \cdot \hat{e}(a, P)^{H_2(R||m)}
= \hat{e}(U, Y_{CA})^{H_2(R||m)} \cdot \hat{e}(R, Y_{CA})
\cdot \hat{e}(Y_{A'}, Y_{CA})^{H_2(m_w||ID')} \cdot H_2(Y_{A'}||id_{A'}) \cdot H_2(R||m))
If flag = N
\hat{e}(S, P) = \hat{e}(dY_{CA}, P) \cdot \hat{e}(H_2(m_{||v} || U) X_P + \sigma, P), H_2(R) || m)
= \hat{e}(U, Y_{CA}) H_2(R) || m) \cdot \hat{e}(R, Y_{CA})
\cdot \hat{e}(Y_A, Y_{CA})^{H_2(m_{||v} || U) H_2(Y_A || id_A) d} H_2(R) || m))
\cdot \hat{e}(Y_P, Y_{CA})^{H_2(m_{||v} || U) H_2(Y_P || id_P) d} H_2(R) || m))
```

### 5.2 Security

We will show that our non-anonymous schemes satisfy the security requirements discussed in section 1.

- **Considerations for verifiability.** For the **VerMR** and **VerAP** algorithms, any verifier can be convinced of the original signer’s agreement on the signed message by using the original signer’s public key \( Y_A \) and identity \( id_A \) to check the proxy signature.

- **Considerations for strong unforgeability.** For the **PSMR** and **PSAP** algorithms (if \( flag = N\)), the proxy signing key \( \sigma' \) consists of the proxy share \( \sigma \) and the proxy signer’s private key \( X_P \). It’s infeasible for anyone else to compute \( X_P \) from \( Y_P \). Hence, only the proxy signer \( U_P \) can generate a valid proxy signature.

- **Considerations for strong identifiability.** For the **VerMR** and **VerAP** algorithms (if \( flag = N\)), any verifier can determine the identity of the corresponding proxy signer by the public key \( Y_P \) and identity \( id_P \) of the proxy signer \( U_P \) from a valid proxy signature.

- **Considerations for strong undeniability.** For the **PSMR** and **PSAP** algorithms (if \( flag = N\)), we find out the proxy signing key \( \sigma' \) includes the proxy signer’s private key \( X_P \). Therefore, once a valid proxy signature is generated, the proxy signer \( U_P \) cannot deny the proxy signature he generated.

- **Considerations for prevention of misuse.** For the **DelGen** algorithm, the original signer \( U_A \) computes a proxy share \( \sigma \) that is composed of his private key \( X_A \) and a warrant \( m_w \). The proxy signer \( U_P \) can only use \( \sigma \) to generate a proxy signature because the verification of \( \sigma \) requires the information \( m_w \). Thus, the proxy signer cannot use the proxy shares for other purpose than generating a proxy signature.

### 5.3 Performance evaluations

In this paper, we propose a self-certified public key system and relative proxy signature schemes from pairings. In this section, we evaluate the performance of the proposed **UKeyGen** algorithm in the self-certified public key system and relative proxy signature schemes (including **DelGen** + **DelVerify**, **PSMR** + **VerMR** and **PSAP** + **VerAP** algorithms) in the proxy signature system. For convenience, we define the following notations to evaluate the performance of the proposed algorithms: UKeyGenP, DelGen + DelVerify, PSMR + VerMR and PSAP + VerAP.

- $T_{EC\_A}$: The time for executing a point addition in $G_1$
- $T_{EC\_M}$: The time for executing a point doubling in $G_1$
- $T_H$: The time for executing a computation of hash function
- $T_P$: The time for executing a computation of the pairing
- $T_m$: The time for executing a modular multiplication computation
- $T_i$: The time for executing a modular inverse computation
- $|x|$: The bit length of the variable x

Table 1. Performance Evaluations

| Algorithms | Computational complexities | Communication costs |
| :--- | :--- | :--- |
| UKeyGenP | $3T_{EC\_A} + 6T_{EC\_M} + 4T_H + 2T_P$ | $3|q| + |id_i|$ |
| DelGen + DelVerify | $T_{EC\_A} + 4T_{EC\_M} + 3T_H + 3T_P$ | $2|q| + |m_w|$ |
| PSMR + VerMR | Anonymity<br>$T_{EC\_A} + 4T_{EC\_M} + 4T_H + 4T_P + 2T_m + T_i$ | $3|q| + |m_w|$ |
| | Non-anonymity<br>$2T_{EC\_A} + 6T_{EC\_M} + 5T_H + 5T_P + 2T_m + T_i$ | |
| PSAP + VerAP | Anonymity<br>$T_{EC\_A} + 5T_{EC\_M} + 4T_H + 4T_P$ | $3|q| + |m_w| + |m|$ |
| | Non-anonymity<br>$2T_{EC\_A} + 7T_{EC\_M} + 5T_H + 5T_P$ | |

## 6 Conclusions

This paper proposes a self-certified pairing-based public key system that brings the advantages of high efficiency and low computation overload than the certified-based one. The CA doesn't need to manage the certificates of all users' public keys and anyone can verify the public key without any additional certificate. What's more, the self-certified public key system is securer than the identity-based one. From the perspective of any user, his private key is only known by himself.

We further propose proxy signature schemes that support anonymous and non-anonymous applications depending on suitable situation. Considering the property of a message, our schemes provide two ways of message recovery and appendix to satisfy the applications of short message and long message, respectively. We finally show our proposed schemes work correctly and satisfy the security requirements.

## References

- 1. A.J. Menezes, T. Okamoto, and S. Vanstone, “Reducing Elliptic Curve Logarithms to Logarithms in a Finite Field,” IEEE Transactions on Information Theory, Vol. 39, 1993, pp. 1639-1646.
- 2. B. Lee, W. Fan, A.C. Squicciarini, S. Ge, and Y. Huang, “The Relativity of Privacy Preservation Based on Social Tagging,” Information Sciences, Vol. 228, 2014, pp. 87-107.
- 3. D.Boneh and X.Boyen, “Short Signatures without Random Oracles,” Eurocrypt’04, 2004, pp. 56-73.
- 4. D. Boneh and M. Franklin, “Identity-Based Encryption from the Weil Pairing,” Advances in Cryptology – Crypto’01, 2001, pp. 213-229.
- 5. D. Boneh, B. Lynn, and H. Shacham, “Short Signatures from the Weil Pairing,” Advances in Cryptology – Asiacrypt’01, 2001, pp. 514-532.
- 6. D.W. Chadwick and K. Fatema, “A Privacy Preserving Authorisation System for the Cloud,” Journal of Computer and System Sciences, Vol. 78, No. 5, 2012, pp. 1359-1373.
- 7. D. Christin, A. Reinhardt, S.S. Kanhere, and M. Hollick, “A Survey on Privacy in Mobile Participatory Sensing Applications,” Journal of Systems and Software, Vol. 84, No. 11, 2011, pp. 1928-1946.
- 8. M. Girault, “Self-Certified Public Key,” Advances in Cryptology—Eurocrypt’02, 1991, pp. 491-497.
- 9. ISO/IEC 9796, “Information Technology — Security Techniques — Digital Signature Scheme Giving Message Recovery,” 1991.
- 10. ISO/IEC 14888-3, “Information technology — Security techniques — Digital Signatures with Appendix — Part 1: General,” 1998.
- 11. A. Joux, “The Weil and Tate Pairings as Building Blocks for Public Key Cryptosystems,” ANTS’02, 2002, pp. 20-32.
- 12. S. Kim, S. Park, and D. Won, “Proxy Signature, Revisited,” Proceedings of the 1st International Conference on Information and Communications Security ICICS’97, 1997, pp. 223-232.
- 13. B. Lee, H.Kim, and K. Kim, “Strong Proxy Signature and its Applications,” SCIS’01, Vol. 2, No. 2, 2001, pp. 603-608.
- 14. M. Mambo, K. Usuda, and E. Okamoto, “Proxy Signatures: Delegation of the Power to Sign Messages,” IEICE Transactions on Fundamentals of Electronics, Communications and Computer Sciences, Vol. E79-A, No. 9, 1996, pp. 1338-1354.
- 15. M. Mambo, K. Usuda, and E. Okamoto, “Proxy Signatures for Delegating Signing Operation,” Proceedings of the ACM Conference on Computer and Communications Security, 1996, pp. 48-56.
- 16. K. Usuda, M. Mambo, T. Uyematsu, and E. Okamoto, “Proposal of an Automatic Signature Scheme Using a Compiler,” IEICE Transactions on Fundamentals of Electronic Communications and Computer Science, Vol. E79-A, No. 1, 1996, pp. 94-101.
- 17. Y.C. Chen, G. Horng, and C.C. Huang, “Privacy Protection in On-Line Shopping for Electronic Documents,” Information Sciences, Vol. 277, 2014, pp. 321-326.
- 18. W. Diffie and M. Hellman, “New Directions in Cryptography,” IEEE Transactions on Information Theory, Vol. IT-22, No. 6, 1976, pp. 644-654.
