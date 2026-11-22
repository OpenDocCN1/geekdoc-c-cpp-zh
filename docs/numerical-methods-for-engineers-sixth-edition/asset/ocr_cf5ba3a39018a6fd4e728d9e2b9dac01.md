Note that the mantissa is usually normalized if it has leading zero digits. For example, suppose the quantity 1/34 = 0.029411765 ... was stored in a floating-point base-10 system that allowed only four decimal places to be stored. Thus, 1/34 would be stored as 0.0294 x 10^0

However, in the process of doing this, the inclusion of the useless zero to the right of the decimal forces us to drop the digit 1 in the fifth decimal place. The number can be normalized to remove the leading zero by multiplying the mantissa by 10 and lowering the exponent by 1 to give 0.2941 x 10^-1

Thus, we retain an additional significant figure when the number is stored.

The consequence of normalization is that the absolute value of m is limited. That is, 1/b <= m < 1 (3.8)

where b = the base. For example, for a base-10 system, m would range between 0.1 and 1, and for a base-2 system, between 0.5 and 1.

Floating-point representation allows both fractions and very large numbers to be expressed on the computer. However, it has some disadvantages. For example, floating-point numbers take up more room and take longer to process than integer numbers. More significantly, however, their use introduces a source of error because the mantissa holds only a finite number of significant figures. Thus, a round-off error is introduced.

# EXAMPLE 3.5 Hypothetical Set of Floating-Point Numbers

Problem Statement. Create a hypothetical floating-point number set for a machine that stores information using 7-bit words. Employ the first bit for the sign of the number, the next three for the sign and the magnitude of the exponent, and the last three for the magnitude of the mantissa (Fig. 3.8).

# FIGURE 3.8 The smallest possible possible floating-point number from Example 3.5.

![](bbox=[0.45, 0.79, 0.73, 0.93])