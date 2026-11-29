Table 594.1: Pattern of bits used to represent decimal numbers using various coding schemes.

| | Decimal | Binary | Gray code | 111 biased | 2-out-of-5 |
|---|---|---|---|---|
| 0 | 0000 | 0000 | 0111 | 00011 |
| 1 | 0001 | 0001 | 1000 | 00101 |
| 2 | 0010 | 0011 | 1001 | 00110 |
| 3 | 0011 | 0010 | 1010 | 01001 |
| 4 | 0100 | 0110 | 1011 | 01010 |
| 5 | 0101 | 0111 | 1100 | 01100 |
| 6 | 0110 | 0101 | 1101 | 10001 |
| 7 | 0111 | 0100 | 1110 | 10010 |
| 8 | 1000 | 1100 | 1111 | 10100 |
| 9 | 1001 | 1101 | | 11000 |
| 10 | 1010 | 1111 | | |
| 11 | 1011 | 1110 | | |
| 12 | 1100 | 1010 | | |
| 13 | 1101 | 1011 | | |
| 14 | 1110 | 1001 | | |
| 15 | 1111 | 1000 | | |

This requirement means there has to be a sequential ordering of the bits used in the value representation. A sequential ordering of bits means that the shift operators cause a uniform pattern of bit movement. For instance, the following two functions are equivalent:

```
```
#include <limits.h>

/*
 * This code assumes that sizeof(int) == 2
 */

unsigned int obj_lhtons(unsigned int h)
{
/*
 * Relies on type unsigned char copying all bits.
 */
 unsigned char *hp = (unsigned char *)&h;
 unsigned int n;
 unsigned char *np = (unsigned char *)&n;

 np[0] = hp[1];
 np[1] = hp[0];
 return n;
}

unsigned int val_lhtons(unsigned int h)
{
 #define MASK ((1U << CHAR_BIT) - 1)
 return ((h & MASK) << CHAR_BIT) | (((h >> CHAR_BIT) & MASK);
}
```
```

Requirements on the value bits of signed integer types are phrased in terms of the value of the corresponding bits in the corresponding unsigned integer type. There is no requirement that other non-integer scalar types be represented using a binary notation.

# C90

These properties of unsigned integer types were not explicitly specified in the C90 Standard.

# Other Languages

Even those languages that contain an unsigned integer type do not specify this level of detail.