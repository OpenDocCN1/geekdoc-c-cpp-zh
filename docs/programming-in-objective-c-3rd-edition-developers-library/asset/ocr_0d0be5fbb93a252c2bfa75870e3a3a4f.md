# The Bitwise AND Operator

When two values are ANDed, the binary representations of the values are compared bit by bit. Each corresponding bit that is a 1 in the first value and a 1 in the second value produce a 1 in the corresponding bit position of the result; anything else produces a 0. If b1 and b2 represent corresponding bits of the two operands, the following table, called a truth table, shows the result of b1 ANDed with b2 for all possible values of b1 and b2.

| b1 | b2 | b1 & b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

For example, if w1 and w2 are defined as short ints, and w1 is set equal to hexadecimal 15 and w2 is set equal to hexadecimal 0c, then the following C statement assigns the value 0x04 to w3:

```
w3 = w1 & w2;
```

You can see this more easily by treating the values of w1, w2, and w3 as binary numbers. Assume that you are dealing with a short int size of 16 bits:

```
w1  0000 0000 0001 0101   0x15
w2  0000 0000 0000 1100   & 0x0c
---------------------------
w3  0000 0000 0000 0100   0x04
```

Bitwise ANDing is frequently used for masking operations. That is, this operator can be used to easily set specific bits of a data item to 0. For example, the following statement assigns to w3 the value of w1 bitwise ANDed with the constant 3.

```
w3 = w1 & 3;
```

This has the effect of setting all the bits in w3, other than the rightmost 2 bits, to 0, and of preserving the rightmost 2 bits from w1.

As with all binary arithmetic operators in Objective-C, the binary bit operators can also be used as assignment operators by tacking on an equals sign. So the statement word &= 15;

will perform the same function as word = word & 15;

and will have the effect of setting all but the rightmost 4 bits of word to 0.