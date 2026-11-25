There is a shortcut when converting from one base to another base (such as 6) to base 10. You can multiply:

```
4 * 216 = 864
2 * 36 = 72
5 * 6 = 30
2 * 1 = 2
968
```

# Binary

Base 2 is the ultimate extension of this idea. There are only two digits: 0 and 1. The columns are as follows:

| Col: | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| Power: | 2^7 | 2^6 | 2^5 | 2^4 | 2^3 | 2^2 | 2^1 | 2^0 |
| Value: | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

To convert the number 8810 to base 2, you follow the same procedure. There are no 128s, so the column 8 is 0.

There is one 64 in 88, so column 7 is 1, and 24 is the remainder. There are no 32s in 24, so column 6 is 0.

There is one 16 in 24, so column 5 is 1. The remainder is 8. There is one 8 in 8, and so column 4 is 1. There is no remainder, so the rest of the columns are 0:

0 1 0 1 1 0 0 0

To test this answer, convert it back:

```
1 * 64 = 64
0 * 32 = 0
1 * 16 = 16
1 * 8 = 8
0 * 4 = 0
0 * 2 = 0
0 * 1 = 0
88
```

# Why Base 2?

The power of base 2 is that it corresponds cleanly to what a computer needs to represent. Computers do not know anything at all about letters, numerals, instructions, or