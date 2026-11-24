Our precision (the number of digits we can represent) is five digits, and each number within that range can be represented exactly.

What happens if we allow one of those digits (the leftmost one, for example) to represent an exponent?

![](bbox=[0.07, 0.15, 0.35, 0.23])

Then +82345 represents the number +2345 × 10⁸. The range of numbers we now can represent is much larger:

```
-9999 × 10⁹ through 9999 × 10⁹
```

or

```
-9,999,000,000,000 through +9,999,000,000,000
```

> Precision The maximum number of significant digits.

However, our precision is now only four digits; that is, only four-digit numbers can be represented exactly in our system. What happens to numbers with more digits? The four leftmost digits are represented correctly, and the least significant digits, are lost (assumed to be 0). FIGURE G.1 shows what happens. Note that 1,000,000 can be represented exactly but -4,932,416 cannot, because our coding scheme limits us to four significant digits.

> Significant digits The digits from the leftmost nonzero digit on the left to the last nonzero digit on the right (plus any 0 digits that are exact).

To extend our coding scheme to represent floating-point numbers, we must be able to represent negative exponents. Examples are

```
7394 × 10⁻² = 73.94
```

and

```
22 × 10⁻⁴ = .0022
```

| NUMBER | POWER OF TEN NOTATION | Sign | Exp | VALUE |
|---|---|---|---|---|
| +99,999 | +9999 × 10¹ | + | 1 9 9 9 9 | +99,990 |
| -999,999 | -9999 × 10² | - | 2 9 9 9 9 | -999,900 |
| +1,000,000 | -1000 × 10³ | + | 3 1 0 0 0 | +1,000,000 |
| -4,932,416 | -4932 × 10³ | - | 3 4 9 3 2 | -4,932,000 |

FIGURE G.1 Coding Using Positive Exponents