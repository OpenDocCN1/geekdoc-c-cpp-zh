After receiving the $ASID_j, M_3, M_4$ and $T_2$ from $S_j$, the smart card of $U_i$ checks timestamp $T_2 - T_2 \le \Delta T$. If timestamp is valid, the smart card of $U_i$ calculates $T_4' = h(AUID_i || SID_i || D_i || N_i || T_2)$ and check whether it is equal to received $M_4$. If they are equal, the smart card of $U_i$ continues to calculate following operations.

+   (a) $SK_j = h(N_i || N_j || [AUID] || ASID_j)$
+   (b) $M_5 = h(SK_j || h(N_2) || T_3)$

After calculating above operations, the smart card of $U_i$ transmits $M_5$ and $T_3$ to $S_j$ via a public channel.

3. When receiving the $M_5$ and $T_3$ from the smart card of $U_i$, $S_j$ first checks $T_4 - T_3 \le \Delta T$. Then, $S_j$ computes $M_5' = h(SK_j || h(N_2) || T_3)$ and compares it with received $M_5$. If they are equal, $S_j$ verifies $U_i$ and the session key between $S_j$ and $U_i$ is $SK_j$.

# 3 Weaknesses of Choi's scheme

Choi's [5] proposed scheme still contains two security issues, which is failed to prevent the smart card loss attacks and provide perfect forward secrecy. Therefore, their scheme also contains a flaw in design for authentication phase. In this section, we make overall analysis and describe as follows.

# 3.1 Smart card loss attack

In the Choi's scheme, $S_j$ stores $UID_i, h(.), C_i, E_i, D_i, E_i$ and $F_i$ into the smart card of $U_i$ while finishing the procedure of registration.
We assume that the attacker picks up $U_i$'s smart card and gets $UID_i, h(.), B_i, C_i, D_i, E_i$ and $F_i$ from it. Then, the attacker intercept the $AUID_i, ASID_j, M_1$ and $M_2$ from the $U_i$'s smart card to $S_j$, he/she can compute following operations to obtain the session key $SK_{ij}$.

+   (a) $h(PW_i || BIO_i) = C_i \oplus B_i$
+   (b) $h(PSK_i) = E_i \oplus h(PW_i || BIO_i)$
+   (c) $N_i = M_4 \oplus h(B_i) \oplus h(PSK)$
+   (d) $N_i = M_3 \oplus h^2(N_i)$
+   (e) $SK_{ij} = h(N_i || N_j || [AUID] || ASID_j)$

From the result above, it proves that Choi's proposed scheme is vulnerable to smart card loss attack.

# 3.2 Lack of perfect forward secrecy

In the Choi's scheme, all of users share the same $h(PSK)$. We suppose that the attacker obtains the $B_i$ which is stored in the smart card of $U_i$ and intercepts the