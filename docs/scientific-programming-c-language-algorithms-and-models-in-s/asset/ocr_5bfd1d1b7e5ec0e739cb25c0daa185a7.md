numbers from 1 to 128. As $N$ is arbitrary, the excess-$N$ notation is preferred over the two's complement when it is necessary or suitable to freely choose the position of the origin on the numeral axes.

There exist other possible representations of negative numbers. Still, as they are only rarely used in practice, we do not cover them in this textbook.

# Exercise 1.6 - Negative numbers in complement and excess-N

![](bbox=[0.1, 0.27, 0.15, 0.38])

Write the opposite of the following numbers in base 10 with the 3-digits complement and the excess-127 notation: 2, 28, 57, 128. Repeat the exercise in base 2, using an appropriate number of digits. Finally, express the given numbers in an uncommon representation such as excess-96.

# 1.3.4 Rational number representation

In the decimal system the integer part of rational numbers is generally separated from the fractional part by means of a dot or decimal point. The formula (1.1) is easily extended to include the case of rational numbers considering the fact that the weight of the digits to the right of the point are negative powers of the base that decrease as we move further to the right.

A number $a$ with $N$ digits right to the point and $M$ on the left equals to

```
a = \sum_{i=-N}^{M-1} c_i b^i. \quad (1.6)
```

For example, 45.127 has a value equal to

```
\sum_{i=-3}^{1} c_i b^i = 7 \times 10^{-3} + 2 \times 10^{-2} + 1 \times 10^{-1} + 5 \times 10^0 + 4 \times 10^1.
```

As usual, the same is valid in base 2; the number 110.01101 is equal to

```
\sum_{i=-5}^{2} c_i b^i = 1 \times 2^{-5} + 0 \times 2^{-4} + 1 \times 2^{-3} + 1 \times 2^{-2} + 0 \times 2^{-1} + + 0 \times 2^0 + 1 \times 2^1 + 1 \times 2^2 = 6.40625_{10}.
```

Analogously to base 10, dividing or multiplying a binary number by a power of 2 means moving the point an appropriate number of places. For an architecture in which the $K$ digits composing a number are fixed it could be