
- The zero is represented by setting all the bits of the exponent and all those of the fractional part of the mantissa to zero.

- The values \(+\infty\) and \(-\infty\) are represented by setting all bits of the exponent equal to 1 and all those of the mantissa equal to 0.

- The value NaN (Not a Number) representing a non-real result (as \(\sqrt{-1}\)) is defined by an exponent equal to 11111111 and a mantissa different from 0.

Note that in this representation the minimum absolute value of the mantissa is \(2^{-23}\) while its maximum is

\(1 + \sum_{i=-23}^{i=-1} 2^i = 1 + 0.5 + 0.25 + 0.125 + ... \simeq 2.\)

As the exponent ranges from -126 to 127, the representable values are comprised between (about) \(2^{-23} \times 2^{-126} = 2^{-149}\) and \(2 \times 2^{127} = 2^{128}\).

To represent the number 22.75 in floating-point binary notation, we could proceed as follows:

- (1) transform the decimal number into binary keeping the decimal point: \(22.75_{10} = 10110.11_2\) (the decimal part \(0.75 = 0.5 + 0.25\) corresponds to the powers \(2^{-1}\) and \(2^{-2}\));

- (2) translate the decimal point to the left such that the number becomes smaller than 2 (i.e., such that the decimal point is immediately to the right of the most significant bit): \(1.011011\);

- (3) multiply the obtained number by a power of two equal to the number of places the decimal point has been moved: \(2^4\), whose representation in excess-127 is \(4+127=131=10000011_2\);

- (4) write the bit of the sign (0), then the first \(n_e\) bits representing the exponent of 2 followed by the fractional part of the mantissa. For \(n_e = 8\) and \(n_m = 23\) we have: \(0\ 10000111\ 0110110000000000000000\).

According to the IEEE 754 Standard rational numbers can be represented in double precision. In this way they follow the convention described above, using 64 bits, of which 11 are allocated to the exponent. In 2008, the quadruple precision representation was defined, as part of the IEEE 754 2008 Standard, using 15 bits for the exponent and 112 bits for the mantissa, for a total length of 128 bits.

Table 1.1 shows the minimum and maximum values of numbers representable in the memory of a 32 bit computer.

Table 1.1. Minimum and maximum values of the representable numbers on a 32 bit computer. For rational numbers the IEEE 754 representation has been used.

| Number classes | Minimum | Maximum |
|---|---|---|
| integer | | |
| unsigned | 0 | 4294967295 |
| signed | −2147483647 | 2147483647 |
| two's complement | −2147483648 | 2147483647 |
| rational (in modulus) | | |
| in single precision | 1.401298 × 10⁻⁴⁵ | 3.402823 × 10³⁸ |
| in double precision | 4.940656 × 10⁻³²⁴ | 1.797693 × 10³⁰⁸ |

## 1.4 The approximation problem

Since the available number of digits is limited, a computer can only represent those numbers whose fractional part can be expressed as a limited sum of powers of 2 exactly. If this is not the case, it is approximated by the nearest one. While 22.75 can be represented exactly, other cases, such as 0.1, cannot. To understand this try to write the latter number in binary notation considering a 32 bit computer.

The same occurs for non-rational, real numbers (such as √2, π, etc.): these numbers have an infinite amount of digits after the decimal point, for which there is not enough space in the computer memory. They can only be approximated by the closest rational number.

This limitation causes a problem which has to be faced each time a computer performs a computation: the rounding error. In practice, all non integer numbers are approximated by the nearest rational number having a finite representation, with a precision of the order of 2⁻ⁿᵐ, where nₘ is the number of bits reserved for the mantissa. Two numbers that differ less than this quantity from each other are considered to be equal on the computer and a number smaller than the smallest representable number equals 0 (this is the case of an underflow error).

Care should be taken with this type of approximation. Though it is harmless in many cases, the error could propagate dramatically in some algorithms, especially the iterative ones, and may become important (a concrete example is given in Chapter 4). Frequent causes of such a catastrophic error are either very different or very similar operands. In the first case, the smaller of the two numbers is less precise because the mantissa needs to be represented with a larger exponent. Consider adding two numbers \( a = 68\,833\,152 \), i.e., \( 0\,1001\,1001\,0000\,0111\,0100\,1001\,1111\,1111\,0000 \) in the IEEE 754 representation, and \( b = 2390\,657\,318\,129\,664 \) (\( 0\,1011\,0010\,0000\,0111\,0100\,1001\,1111\,0000 \)). To carry out this addition, we need to organize these numbers in columns. To this purpose, we need to express the smallest two (\( a \)) with the same exponent of 2 as the biggest (\( b \)) in IEEE 754 notation. The exponent of \( a \) is 26, while that of \( b \) is 51. The difference between these two numbers is 25. Thus, we need to rewrite the mantissa of \( a \) moving the digits 25 places to the right. As the maximum number of digits of the mantissa is 23, the resulting mantissa of \( a \) is represented by a sequence of zeros:

- 0 1011 0010 0000 0000 0000 0000 0000 0000 0000 + ...
- 0 1011 0010 0000 0111 0100 1001 1111 1111 0000
- 0 1011 0010 0000 0111 0100 1001 1111 1111 0000
- 0 1011 0010 0000 0111 0100 1001 1111 1111 0000

and the sum is \( a + b = b \), which is obviously nonsense!

The second type of error often occurs when subtracting two numbers that are close to each other. This is easily understood by considering some examples in the more familiar base 10 (though similar examples can be found in any other base). Suppose we represent floating-point numbers with 3 significant digits after the decimal point. The number 1000 is represented as \( a = 1.000 \times 10^3 \), while the number \( 999.8 \) as \( b = 9.998 \times 10^2 \).

The difference is \( (a - b) = 0.2 \). However, to perform this calculation in floating-point representation, the smallest number first needs to be expressed with the same power of 10 as the one of the higher number. This causes a loss of significant digits: \( b - b' = 0.999 \times 10^3 \). Consequently, the difference becomes

> \( (1.000 - 0.999) \times 10^3 = 10^{-3} \times 10^3 = 1.0 \).

Though the precision of each single number is of order \( 10^{-3} \), the approximate value is larger by a factor 5 with respect to the true value! In some cases, this type of error can be avoided (or at least reduced) by reformulating the expression which is to be calculated.

Suppose, \( x = 3.451 \times 10^0 \) and \( y = 3.45 \times 10^0 \) are given, and we need to calculate \( \Delta = (x^2 - y^2) = 0.006901 = 6.901 \times 10^{-3} \). If we first calculate the squares \( x^2 = 11.909\,401 = 1.1909\,10^1 \) and \( y^2 = 11.9025 = 1.190 \times 10^1 \), we find \( \Delta = 0 \). A disastrous result, especially if \( \Delta \) is the denominator in some expression.

Instead, by reformulating the expression as \( \Delta = (x^2 - y^2) = (x - y)(x + y) \), we find \( (x - y) = (3.451 - 3.450) \times 10^0 = 0.001 \times 10^0 = 1.000 \times 10^{-3} \), while \( (x + y) = (3.451 + 3.450) \times 10^0 = 6.901 \times 10^0 \), and thus, \( \Delta = 1.000 \times 10^{-3} \times 6.901 \times 10^0 = 6.901 \times 10^{-3} \).

In numerical computation, unlike analytical calculus, the order in which operations are executed is extremely important, as is the order of magnitude of the terms subject to arithmetic operations. Depending on these operations, they should be neither too different from each other, nor be too similar.

## The birth of positional systems

In ancient times, calculations were performed using an instrument called abacus: a slab with several parallel grooves where pebbles (calculus in Latin) were placed. The grooves represented the powers of the base and the number of pebbles they contained the weight assigned to each of them. The positional system for writing numbers imitates the way the abacus works. The first known positional system dates back to ancient Babylonia and was in base 60. The symbol corresponding to our 1, reproducing the presence of a single pebble in the appropriate groove of the abacus, was a vertical cuneiform sign. Each time there was just one pebble in a groove of the abacus, the Babylonians marked this sign in the corresponding position. They were also the first to introduce a symbol representing the absence of pebbles, the zero, which was shaped as two inclined parallel signs.

## Fibonacci's Liber Abaci

For a long time, the way of writing numbers and the way of using them in calculations were different. For example, the Europeans only started using the positional system in 1202, the year in which Leonardo Fibonacci published his Liber abaci. In those times, writing numbers principally served to track money loans. To register the amount of money lent or deposited, cuts or roman numbers on sticks were engraved. These sticks were then halved longitudinally and one piece was given to the debtor, while the other served the creditor. The word stockholder derives from this practice and quite literally means the owner of a credit bill or stick (i.e., stock in old English).
