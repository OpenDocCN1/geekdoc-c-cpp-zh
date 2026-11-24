| Decimal | Normalization | Exponent | Sign | Biased exponent (exponent + bias) | Fraction |
|---|---|---|---|---|---|
| 123.456 | 1.1101101 x 2^6 | 6 | 0 | 1000,0101 | 1110110,11100101,01111001 |

```
[(-1)^sign] x [1.Fraction] x [2^(Biased exponent - 127)]
[(-1)^0] x [1.1101101,11100101,01111001] x [2^(1000,0101 - 1000,0111)]
= 0111,1111
= 1.1101101,11100101,01111001 * 2^6
= 1.929000022717e64
-123.456001281738
```

Figure 3.37: Floating-point representation of 123.456.

# 3.4.3 Display precision and range of floating-point numbers

The biased exponent indicates the location of the decimal point in the data and determines the range of floating-point numbers as shown in Figure 3.38. The range of the biased exponent of float type is -127 to +128; therefore, float can represent numbers from -2^128 to +2^128.

| Number of bits | Sign bit s | Biased exponent | Fraction m |
|---|---|---|---|
| Number of bits | 1 | 8 | 23 |

| | Number of bits | Range | Equivalent range in decimal | Notes |
|---|---|---|---|---|
| Exponent | 8 | -2^(1-2^7) ~ -1 | -1.28*127 | Signed number |
| Range of float | | -2^128 ~ +2^128 | -3.40*10^38 ~ +3.40*10^38 | |
| Fraction | 23 | | | Unsigned number |
| Precision of float | | 2^23 | 8388608 (7 digits) | At most 7 significant figures |

Figure 3.38: Display precision and range of floating-point numbers.

The number of bits in fraction determines the precision of float; 2 to the 23rd power has seven digits when converted to decimal. This means that there are at most seven significant figures, but only the first six are guaranteed to be correct. In other words, the precision of float type is six or seven significant figures.

Similarly, the precision of double type is at most 16 digits.

In conclusion, as shown in Figure 3.39, both display and storage of decimal real numbers have their own set of rules, which we need to understand. It is particularly worth noting that we should avoid checking whether two real numbers are equal as the result may be unexpected.