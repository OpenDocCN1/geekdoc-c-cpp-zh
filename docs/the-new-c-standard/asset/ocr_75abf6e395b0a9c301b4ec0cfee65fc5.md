Some implementations emulate the larger representations by joining together several smaller representations. For instance, the Apple numerics implementation on the POWER PC uses two doubles, each using 64 bits, to represent a long double, occupying 128 bits. [50] The POWER PC processor does not support operations on 128-bit floating-point types; they are implemented with some software support. The exponents are adjusted so that the least significant component has an exponent that is at least 54 (representing a value of $2$ to $54)$ less than the most significant component. This arrangement increases the precision of the significant (unless it is near the smallest normal value) but does not change the range of possible exponents. The original IBM 390 floating-point format [1230] (base 16) also used two doubles to represent a long double. In some cases the sequence of value bits, in the object representation, may be disjunct. For instance, the Motorola 68000 only uses 80 bits of the possible 96 bits in its double extended object representation. [985]

For those applications requiring even greater precision, use of four doubles (providing 212 bits of significant) has been proposed. [382]

# Coding Guidelines

Goldberg [510] is recommended reading for developers working with floating-point types. The following provides a rough-and-ready introduction to error analysis.

Assume $alg$ represents the value returned by the C algorithm for the mathematically exact function $f$, the error is (for simplicity assume a single argument $x$):

```
error = alg(x) - f(x) (330.1)
```

If $alg$ is a good approximation to $f$, another way to look at this is to say the result returned by $alg$ at $x$ corresponds to the exact value at the point $x+e$, where $e$ is a very small displacement from $x$:

```
$alg(x) \approx f(x+e)$ (330.2)
```

Taking the first two terms from a Taylor series expansion about $x$ (assuming $f$ does not contain any discontinuities):

```
$f(x+e) \approx f(x) + e * f'(x)$ (330.3)
```

Combining the preceding three equations we get:

```
error $= \quad alg(x) - f(x)$ (330.4)
$\begin{array}{lll} \approx & f(x+e) - f(x) & (330.5) \\ \approx & f(x) + e * f'(x) - f(x) & (330.6) \\ \approx & e * f'(x) & (330.7) \end{array}$
```

showing that the error is proportional to the derivative of the function. To within the approximations used, the algorithm used is not a factor in the error analysis; the mathematical function used to solve the application-domain problem is the important factor.

The formula given in mathematical textbooks usually assume infinite precision and are not well-behaved when less precision is used. [713] A well-known example is computing the area of a triangle using Heron’s formula:

```
Area = sqr t (s(s-x)(s-y)(s-z)) (330.8)
```