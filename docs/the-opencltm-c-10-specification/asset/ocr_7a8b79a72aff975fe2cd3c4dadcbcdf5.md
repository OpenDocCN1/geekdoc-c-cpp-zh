```
gentype fma(gentype a, gentype b, gentype c);
```

Returns the correctly rounded floating-point representation of the sum of $\mathbf{c}$ with the infinitely precise product of $\mathbf{a}$ and $\mathbf{b}$. Rounding of intermediate products shall not occur. Edge case behavior is per the IEEE 754-2008 standard.

# fmod

```
gentype fmod(gentype x, gentype y);
```

Modulus. Returns $x - y * \mathrm{trunc}(x/y)$.

# fract

$\mathrm{fract}[20]$:

```
gentype fract(gentype x, gentype *iptr);
```

Returns $fmin(x - \mathrm{floor}(x), \;0x1.ffffeep-1f)$.

$\mathrm{floor}(x)$ is returned in $\mathrm{iptr}$.

# frexp

```
gentype frexp(gentype x, int *exp);
```

Extract mantissa and exponent from $\mathbf{x}$. For each component the mantissa returned is a half with magnitude in the interval $[1/2, 1)$ or 0. Each component of $\mathbf{x}$ equals mantissa returned $* 2^{\mathrm{expo}}$.

# modf

```
gentype modf(gentype x, gentype *iptr);
```

Decompose a floating-point number. The modf function breaks the argument $\mathbf{x}$ into integral and fractional parts, each of which has the same sign as the argument. It stores the integral part in the object pointed to by $\mathrm{iptr}$.

# nan

```
float nan(uint nancode);
double nan(ulong nancode);
half nan(ushort nancode);
```