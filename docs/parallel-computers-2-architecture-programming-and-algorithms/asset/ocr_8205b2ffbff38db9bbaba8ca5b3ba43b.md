# (2) Vector addition

```
CALL VADD (A, I, B, J, C, K, N)
```

$C_{mk} \leftarrow B_{mj} + A_{ml}, \quad m = 0, 1, ..., N-1.$

The time for N operations is:

$t = N + 1 \text{ } \mu\text{s},$

therefore

$r_{\infty} = 1(2) \text{ Mflop/s}, \quad n_{1/2} = 1.$

# (3) Vector multiplication

```
CALL VMUL (A, I, B, J, C, K, N)
```

$C_{mk} \leftarrow B_{mj} * A_{ml}, \quad m = 0, 1, ..., N-1.$

The time for N operations is:

$t = N + 2 \text{ } \mu\text{s},$

therefore

$r_{\infty} = 1(2) \text{ Mflop/s}, \quad n_{1/2} = 2.$

# (4) Vector division

```
CALL VDIV (A, I, B, J, C, K, N)
```

$C_{mk} = B_{mj} / A_{ml}, \quad m = 0, 1, ..., N-1.$

The time for N operations is:

$t = 1.83(N + 3) \text{ } \mu\text{s},$

therefore

$r_{\infty} = 0.55(0.55) \text{ Mflop/s}, \quad n_{1/2} = 3,$

and we see that, because the calculation is dominated by arithmetic, the faster memory does not increase the performance.

# (5) Vector exponential

```
CALL VEXP (A, I, C, K, N)
```

$C_{mk} \leftarrow \exp(A_{ml}), \quad m = 0, 1, ..., N-1.$

The time for N exponentials is:

$t = 4.87(N + 0.3) \text{ } \mu\text{s},$

therefore

$r_{\infty} = 0.2 \text{ Mflop/s}, \quad n_{1/2} = 0.3.$

# (6) Dot product

```
CALL DOTPR (A, I, B, J, C, N)
```

$C \leftarrow \sum_{m=0}^{N-1} A_{mi} * B_{mj}.$