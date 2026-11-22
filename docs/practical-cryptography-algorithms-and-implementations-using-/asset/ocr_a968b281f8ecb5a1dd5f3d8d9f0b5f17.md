curves are preferred so that a curve can be free from cusps or self-intersections. An elliptic curve is said to be nonsingular when it satisfies the following condition:

```
4a^3 + 27b^2 \neq 0
(9.2)
```

An elliptic curve generated using Equation (9.1) is illustrated in Figure 9.1.

Although an elliptic curve over the real numbers is a good approach to understand the properties of an elliptic curve, it requires higher computational time to perform various operations and is sometimes inaccurate due to the rounding errors. However, cryptographic schemes require fast and precise arithmetic. Consequently, two types of elliptic curves are utilized in cryptographic applications:

+   1. Prime curves over a \( Z_p \), where \( p \) is a prime number and \( p > 3 \). All the variables and the coefficients are taken from a set of integers from 0 to \( p - 1 \), and calculations are performed over modulo \( p \).
+   2. Binary curve over Galois field (\( 2^m \)), also known as \( GF(2^m) \), where all the variables and coefficients are taken on the values in \( GF(2^) \) and calculations are performed over \( GF(2^) \).

Since prime curves do not have any extended bit fiddling operation [3] analogous to the binary curve, they are suitable for software implementations. Consequently, prime curve-based ECC is explained in this chapter with its pseudocodes, examples, and implementations.

![](bbox=[0.24, 0.64, 0.76, 0.86])

Figure 9.1 An example of an elliptic curve where \( a = b = 1 \).