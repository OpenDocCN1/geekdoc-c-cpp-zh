following notations to evaluate the performance of the proposed algorithms: UKeyGenP. DeleGen + DeleVerify; PSAP + VerAP and PSAP + VerAP.

+   * $T_{EC\_A}$: The time for executing a point addition in $G_1$
+   * $T_{EC\_M}$: The time for executing a point doubling in $G_1$
+   * $T_H$: The time for executing a computation of hash function
+   * $T_P$: The time for executing a computation of the pairing
+   * $T_m$: The time for executing a modular multiplication computation
+   * $T_i$: The time for executing a modular inverse computation
+   * $|x|$: The bit length of the variable x

Table 1 illustrates the performance evaluations in terms of the communication costs and computational complexities.

# Table 1. Performance Evaluations

| Algorithms | Computational complexities | Communication costs |
| :--- | :--- | :--- |
| UKeyGenP | $3T_{EC\_A} + 6T_{EC\_M} + 4T_H + 2T_P$ | $3|q| + |id_i|$ |
| DeleGen + DeleVerify | $T_{EC\_A} + 4T_{EC\_M} + 3T_H + 3T_P$ | $2|q| + |m_w|$ |
| PSMR + VerMR | Anonymity<br>$T_{EC\_A} + 4T_{EC\_M} + 4T_H + 4T_P + 2T_m + T_i$ | $3|q| + |m_w|$ |
| | Unanonymity<br>$2T_{EC\_A} + 6T_{EC\_M} + 5T_H + 5T_P + 2T_m + T_i$ | |
| PSAP + VerAP | Anonymity<br>$T_{EC\_A} + 5T_{EC\_M} + 4T_H + 4T_P$ | $3|q| + |m_w| + |m|$ |
| | Unanonymity<br>$2T_{EC\_A} + 7T_{EC\_M} + 5T_H + 5T_P$ | |

# 6 Conclusions

This paper proposes a self-certified pairing-based public key system that brings the advantages of high efficiency and low computation overload than the certified-based one. The CA doesn't need to manage the certificates of all users' public keys and anyone can verify the public key without any additional certificate. What's more, the self-certified public key system is securer than the identity-based one. From the perspective of any user, his private key is only known by himself.

We further propose proxy signature schemes that support anonymous and non-anonymous applications depending on suitable situation. Considering the property of