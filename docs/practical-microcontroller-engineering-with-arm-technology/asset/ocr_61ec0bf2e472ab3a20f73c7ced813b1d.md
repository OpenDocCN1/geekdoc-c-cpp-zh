![](bbox=[0.1, 0.09, 0.85, 0.2])

+   2. The 8-bit Exponent field is a *biased* exponent value and a biased value of 127 must be subtracted from this biased exponent. Exponent, to get the real or the true exponent value for the given floating point number. The reason for using this biased exponent is to enlarge the range of the floating-point numbers.

+   3. The 23-bit Fraction field contains 23-bit binary significant bits (significands) after the decimal point. The key is that between bit 23 and bit 22, or between the *Exponent* and the *Fraction* fields, a binary point exists and this must be kept in mind when converting this single-precision floating-point number to its real value.

The real or the true value of a single-precision floating point number can be calculated as

```
True Value = $(-1)^{Sign} \times 2^{(Exponent-127)} \times (1.0 + Fraction)$ (11.3)
```

When using Eq. (11.3) to calculate the true value for a given single-precision floating-point number, the following issues must be considered:

+   1. If the biased exponent, Exponent, is in the range 0 < Exponent < 0xFF, the value of the true floating-point number is a normalized and it can be calculated by using the Eq. (11.3).

+   2. If the biased exponent, Exponent, is 0, the following possible results exist:
+   * If the Fraction is 0 and the Sign bit is 0, then the true value is 0 (+0).
+   * If the Fraction is 0 but the Sign bit is 1, then the true value is 0 (-0).
+   * If the Fraction is not 0, then the true value is a subnormal or a denormalized value and its true value should be calculated by using Eq. (11.4):

```
True Value = $(-1)^{Sign} \times 2^{-126} \times (0.0 + Fraction)$ (11.4)
```

+   3. If the biased exponent, Exponent, is equal to 0xFF (11111111B), the following possible results are existed:

+   * If the Fraction is 0 and the Sign bit is also 0, then the true value is infinite (+∞).
+   * If the Fraction is 0 and the Sign bit is 1, then the true value is also infinite (−∞).
+   * If the Fraction is not 0, then it is a special code or known as NaN (Not a Number).

A NaN value can be categorized into a signaling NaN or a quiet NaN, and this is defined as follows:

+   1. If bit-22 of the Fraction is 0, it is a signaling NaN.
+   2. If bit-22 of the Fraction is 1, it is a quiet NaN.

Table 11.2 shows a summarization for these possible results. The IEEE 754 standard specifies a binary32 as a data type for a single-precision floating-point number.