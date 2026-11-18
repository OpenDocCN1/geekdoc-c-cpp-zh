# 5 Analysis

In section 5.1, we show the correctness of our schemes. Taking the security requirements into account, we only discuss the non-anonymous way in section 5.2 due to the trustiness assumption in the anonymous way. Finally, we give the performance evaluation in section 5.3.

# 5.1 Correctness

The correctness of our schemes is deserved as follows.

```
For the UKeyGenP algorithm,
\hat{e}(X_i, P) = \hat{e}(W_i + H(V_i||id_i)Y_{CA}, P)
= \hat{e}(N_i Y_{CA} + (H_2(Y_i||id_i) - 1)X_{CA}Y_i + H(V_i||id_i)Y_{CA}, P)
= \hat{e}(n_i P + H(V_i||id_i)P + (H_2(Y_i||id_i) - 1)Y_i, Y_{CA})
= \hat{e}(Y_i + (H_2(Y_i||id_i) - 1)Y_i, Y_{CA})
= \hat{e}(Y_i, Y_{CA})^{H_2(Y_i||id_i)}
```

```
For the DeleVerify algorithm,
\hat{e}(\sigma, P) = \hat{e}(X_{A'}, P)^{H_2(m_w||ID')} \cdot \hat{e}(U Y_{CA}, P)
= \hat{e}(Y_{CA}, Y_{CA})^{H_2(m_w||ID')} \cdot H_2(Y_{A'}||id_{A'}) \cdot \hat{e}(U, Y_{CA})
```

```
For the VerMR algorithm,
If flag = A
m = r \cdot H_3(\hat{e}(d_{ID_A}, P))
= r \cdot H_3(\hat{e}(S.P, \hat{e}(a, P)^r))
= r \cdot H_3(\hat{e}(S.P) \cdot \hat{e}(U, Y_{CA})^r \cdot \hat{e}(Y_{A'}, Y_{CA})^{r \cdot H_2(m_w||ID')} \cdot H_2(Y_{A'}||id_{A'})) (mod q)
If flag = N4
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
If flag = N4
```