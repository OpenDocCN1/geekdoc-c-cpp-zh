yields the exchange option pricing formula of Theorem 4.7.

*Options on the discrete geometric mean.* These derivatives give the holder the right to exchange the geometric mean of the asset price observed at discrete points in time \( T_k \), i.e.

```
\(\bar{X}_{\text{Geo}}(T_{\bar{N}}) = \sqrt[\bar{N}]{\prod_{k=1}^{\bar{N}} X(T_k)}\) (4.62)
```

for either a cash amount (the “fixed strike” case) or the value of the underlying asset at maturity (the “floating strike” case). The time \( T_N \) payoff is thus given by

```
\(\left( \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} - K \right) \mathbb{I} \left\{ \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} > K \right\}\) (4.63)
```

and

```
\(\left( X(T_{\bar{N}}) - K \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} \right) \mathbb{I} \left\{ X(T_{\bar{N}}) > K \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} \right\}\) (4.64)
```

respectively. If the option already has been in existence for a while and the current geometric mean is \(\bar{X}_{\text{Geo}}(t)\) based on \(\bar{N}\) observations, then, supposing that there are still \( N \) observations to follow, (4.62) becomes

```
\(X_{\text{Geo}}(T_{\bar{N}}) = (X_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} \prod_{k=1}^{\bar{N}} X(T_k)^{\frac{1}{\pi+N}}\) (4.65)
```

and the payoff expressions change accordingly. For this latter, more general case, we write the price of a fixed strike geometric average option as

```
\((\bar{X}_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} V_t^{(1)} - K V_t^{(2)}\) (4.66)
```

and the floating strike geometric average option as

```
\(V_t^{(1)} - K(\bar{X}_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} V_t^{(2)}\) (4.67)
```

where the inputs for (4.52) to calculate \( V_t^{(1)} \) and \( V_t^{(2)} \) in each of the two cases are given in Table 4.1.

*Forward start options.* These are options expiring at some time \( T_2 \), the exercise price of which is set equal to the observed asset price \( X_1(T_1) \) at some (pre-determined) future date \( T_1 < T_2 \). The time \( T_2 \) payoff of a forward start call is thus

```
\(\max(X_1(T_2) - X_1(T_1), 0)\)
```

and the Skipper/Buchen inputs are \( N = 1, M = n = 2, m = 1, \bar{i}(i) = 1, \bar{k}(k) = k \),

```
\(S = 1 \quad A = (-1 \ 1) \quad a = 1\)
```