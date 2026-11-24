If w1 and w2, were set equal to hexadecimal 5e and d6, respectively, the result of w1 Exclusive-ORed with w2 would be hexadecimal e6, as illustrated:

```
w1      0000 0000 0101 1110      0x5e
w2      0000 0000 1101 0110 ^   0x6d
                                -------
0000 0000 1110 1000      0xe8
```

# The Ones Complement Operator

The ones complement operator is a unary operator, and its effect is to simply “flip” the bits of its operand. Each bit of the operand that is a 1 is changed to a 0, and each bit that is a 0 is changed to a 1. The truth table is provided here simply for the sake of completeness.

| b1 | ~b1 |
|---|---|
| 0 | 1 |
| 1 | 0 |

If w1 is a short int that is 16 bits long and is set equal to hexadecimal a52f, then taking the ones complement of this value produces a result of hexadecimal 5ad0:

```
w1      1010 0101 0010 1111      0xa52f
~w1     0101 1010 1101 0000      0x5ad0
```

The ones complement operator is useful when you don’t know the precise bit size of the quantity that you are dealing with in an operation, and its use can help make a program less dependent on the particular size of an integer data type. For example, to set the low-order bit of an int called w1 to 0, you can AND w1 with an int consisting of all 1s except for a single 0 in the rightmost bit. So a statement in C such as this one works fine on machines on which an integer is represented by 32 bits:

```
w1 &= 0xFFFFFFFF;
```

If you replace the preceding statement with this one, w1 will be ANDed with the correct value on any machine:

```
w1 &= ~1;
```

This is because the ones complement of 1 will be calculated and will consist of as many leftmost 1 bits as necessary to fill the size of an int (63 leftmost bits on a 64-bit integer system).

Now it is time to show an actual program example that illustrates the use of the various bit operators (see Program 10.4).