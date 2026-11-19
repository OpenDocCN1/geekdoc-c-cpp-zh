```
{
// a's leftmost bit is 0
}
```

In this example, a & mask is not 0 because 161 is greater than 127 and the leftmost bit must be 1. Please be aware that != 0 and == 1 are different because a & mask is actually 0X80 (i.e., 128 in decimal), not 1. The bit-wise AND operator & is useful for masking numbers: setting some bits to zero, while leaving the other bits unaffected.

| 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |

The second bit-wise operator is OR (|) used between two numbers. If the bit from either number is 1, the resultant bit is 1. If both are zero, then the resultant bit is zero.

The third operator is the bit-wise shift left operation <<. It moves bits to the left and adds zeros to the right. Table 18.5 (a) shows left-shifting by two. The leftmost two bits are discarded (marked as -) and two zeros are added to the right: 0110 1001b becomes 1010 0100b. The bit-wise shift right operation (>>) moves bits to the right and adding zeros to the left. Table 18.5 (b) shows an example of shifting right by two. The rightmost two bits are discarded (marked as -) and two zeros are added to the left. 0110 1001b becomes 0001 0101b. Shifting right by one is equivalent to division by two. Shifting left by one is equivalent to multiplication with two (ignoring overflow).

| original | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | << 2 |
|---|---|---|---|---|---|---|---|---|---|
| new | - | - | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| original | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | >> 2 |
| new | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | - | - |

The following program shows how to use bit-wise operations:

```
// CH18:decimal/bits.c
# include <stdio.h>
# include <stdlib.h>
# include <string.h>
int main ( int argc , char * argv )
{
   unsigned char a = 129; // decimal 129, hexadecimal 0X81
   unsigned char b = 0XF0; // decimal 240
   // a = 1000 0001
   // b = 1111 0000
   unsigned char c = a & b;
   // c = 1000 0000
   printf("%d, %X\n", c, c); // decimal 128, hexadecimal 80
   unsigned char d = a | b;
   // d = 1111 0001
   printf("%d, %X\n", d, d); // decimal 241, hexadecomal F1
```