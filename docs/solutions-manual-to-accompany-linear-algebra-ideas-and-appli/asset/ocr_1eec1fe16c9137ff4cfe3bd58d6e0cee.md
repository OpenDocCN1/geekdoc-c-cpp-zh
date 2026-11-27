We next compute the QR decomposition of \( R_1 Q_1 \):

```
\( R_1 Q_1 = Q_2 R_2 \)
```

In general, we define \( Q_k \) and \( R_k \) inductively as the QR decomposition of \( R_{k-1} Q_{k-1} \):

```
\( R_{k-1} Q_{k-1} = Q_k R_k \quad (8.22) \)
```

# **Theorem 8.4** Let \( Q_k \) and \( R_k \) be as defined above and let \( P_k \) and \( A^k = P_k S_k \) be the QR factorization of \( A^k \). Then

```
\( P_k = Q_1 Q_2 \dots Q_k \\
S_k = R_k R_{k-1} \dots R_1 \\
(8.23) \)
```

In particular

```
\( S_k (S_{k-1})^{-1} = R_k \\
(P_{k-1})^{-1} P_k = Q_k \\
(8.24) \)
```

Proof. Let

```
\( A_k = Q_k R_k \\
= R_{k-1} Q_{k-1} \\
= Q_{k-1}^{-1} Q_{k-1} R_{k-1} Q_{k-1} \\
= Q_{k-1}^{-1} A_{k-1} Q_{k-1} \\
(8.25) \)
```

Applying the same equality to \( A_{k-1} \), and then to \( A_{k-2}, \dots \), shows that

```
\( A_k = Q_{k-1}^{-1} Q_{k-2}^{-1} \dots Q_1^{-1} A Q_1 Q_2 \dots Q_{k-1} \quad (8.26) \)
```

Since \( A_k = Q_k R_k \), this implies that

```
\( Q_1 \dots Q_{k-1} Q_k R_k = A Q_1 Q_2 \dots Q_{k-1} \\
Q_1 \dots Q_k R_k R_{k-1} \dots R_1 = A Q_1 \dots Q_{k-1} R_{k-1} \dots R_1 \)
```

For \( k=2 \), this equality implies

```
\( Q_1 Q_2 R_2 R_1 = A Q_1 R_1 = A^2 \)
```

For \( k=3 \) we conclude

```
\( Q_1 Q_2 Q_3 R_3 R_2 R_1 = A Q_1 Q_2 R_2 R_1 = A^3 \)
```

In general, it follows from mathematical induction that

```
\( A^k = Q_1 \dots Q_k R_k \dots R_1 \quad (8.27) \)
```