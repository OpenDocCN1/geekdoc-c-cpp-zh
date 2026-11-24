Table 3 The Binary And, Or, and Xor Operations

| a | b | a & b | `a | b` | a ^ b |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

You sometimes see the `|` operator being used to combine two bit patterns. For example, the symbolic constant `BOLD` is the value 1, and the symbolic constant `ITALIC` is 2. The binary `or` combination `BOLD | ITALIC` has both the bold and the italic bit set:

```
0 ....0000001
| 0 ....0000010
0 ....0000011
```

Besides the operations that work on individual bits, there are two `shift` operations that take the bit pattern of a number and shift it to the left or right by a given number of positions.

The left shift (`<<`) moves all bits to the left, filling in zeroes in the least significant bits. Shifting to the left by `n` bits yields the same result as multiplication by `2^n`. The right shift (`>>`) moves all bits to the right, propagating the sign bit. Therefore, the result is the same as integer division by `2^n`, both for positive and negative values.

The expression `1 << n` yields a bit pattern in which the `n`th bit is set (where the `0` bit is the least significant bit).

To set the `n`th bit of a number, carry out the operation `x = x | 1 << n`

To check whether the `n`th bit is set, execute the test `if ((x & 1 << n) != 0) :`

![](bbox=[0.4, 0.65, 0.75, 0.76])

![](bbox=[0.4, 0.8, 0.75, 0.9])

**Figure 1** The Shift Operations