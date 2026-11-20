
The _BV macro stands for Bit Value. Its argument indicates which bit in the number would be set when this macro is used. As you must have guessed, during processing the macro _BV(3) would get expanded to 1 << 3.

Note the use of the format specifier %02x in the printf() function. This ensures that the output is printed in 2 columns, with a leading 0, if required. Thus the output of both the programs would be 08.

## Bitwise AND Operator

This operator is represented as &. Remember it is different than &&, the logical AND operator. The & operator operates on two operands. While operating upon these two operands they are compared on a bit-by-bit basis. Hence both the operands must be of the same type (either char or int). The second operand is often called an AND mask. The & operator operates on a pair of bits to yield a resultant bit. The rules that decide the value of the resultant bit are shown in Figure 21.6.

| First bit | Second bit | First bit & Second bit |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

![](img/ba4d03fb54edbb0717add6d6c33d7c02_474_0.png)

This can be represented in a more understandable form as a ‘Truth Table’ shown in Figure 21.7.

| & | 0 | 1 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |

![](img/ba4d03fb54edbb0717add6d6c33d7c02_474_1.png)

The example given in Figure 21.8 shows more clearly what happens while ANDing one operand with another. The rules given in the Figure 21.7 are applied to each pair of bits one-by-one.

![](img/ba4d03fb54edbb0717add6d6c33d7c02_475_0.png)

## Figure 21.8

Work through the Truth Table and confirm that the result obtained is really correct.

Thus, it must be clear that the operation is being performed on individual bits, and the operation performed on one pair of bits is completely independent of the operation performed on the other pairs.

## Utility of AND Operator

AND operator is used in two situations:

- (a) To check whether a particular bit of an operand is ON or OFF.
- (b) To turn OFF a particular bit.

Both these uses are discussed in the following example.

Suppose, from the bit pattern 10101101 (0xAD) of an operand, we want to check whether bit number 5 is ON (1) or OFF (0). Since we want to check the bit number 5, the second operand for the AND operation should be 00100000. This second operand is often known as AND mask. The ANDing operation is shown below.

```
10101101 Original bit pattern
00100000 AND mask
--------
00100000 Resulting bit pattern
```

The resulting value we get in this case is 32 (or 0x20), i.e., the value of the second operand. The result turned out to be 32 (or 0x20) since the fifth bit of the first operand was ON. Had it been OFF, the bit number 5 in the resulting bit pattern would have evaluated to 0 and the complete bit pattern would have been 00000000.

Thus, depending upon the bit number to be checked in the first operand, we decide the second operand, and on ANDing these two operands the result decides whether the bit was ON or OFF. If the bit is ON (1), the resulting value turns out to be a non-zero value, which is equal to the value of second operand. If the bit is OFF (0), the result is zero, as seen above.

Let us now turn our attention to the second use of the AND operator. As you can see, in the bit pattern 10101101 (0xAD), 3rd bit is ON. To put it off, we need to AND the 3rd bit with 0. While doing so the values of other bits in the pattern should not get disturbed. For this we need to AND the other bits with 1. This operation is shown below.

```
10101101 Original bit pattern
11110111 AND mask
=========
10100101 Resulting bit pattern
```

The following program puts this logic into action:

```
#include <stdio.h>
void showbits ( unsigned char ) ;
int main()
{
    unsigned char num = 0xAD, j ;
    printf ( "\nValue of num = " ) ;
    showbits ( num ) ;
    j = num & 0x20 ;
    if ( j == 0 )
        printf ( "\nIts fifth bit is off" ) ;
    else
        printf ( "\nIts fifth bit is on" ) ;
    j = num & 0x08 ;
    if ( j == 0 )
        printf ( "\nIts third bit is off" ) ;
    else
    {
        printf ( "\nIts third bit is on" ) ;
        num = num & 0xF7 ;
        printf ( "\nNew value of num = %d", showbits ( num ) ) ;
        showbits ( num ) ;
        j = num & 0x08 ;
        if ( j == 0 )
            printf ( "\nNow its third bit is turned off" ) ;
    }
return 0 ;
}
```

```
void showbits ( unsigned char n )
{
    int i ;
    unsigned char j, k, andmask ;
    for ( i = 7 ; i >= 0 ; i-- )
    {
        j = i ;
        andmask = 1 << j ;
        k = n & andmask ;
        k == 0 ? printf ( "0" ) : printf ( "1" ) ;
    }
}
```

And here is the output...

Value of num = 10101101
Its fifth bit is on
Its third bit is on
New value of num = 10100101
Now its third bit is turned off

Note the use of && operator in the statements:

```
j = num & 0x20;
j = num & 0x08;
num = num & 0xF7;
```

A quick glance at these statements does not indicate what operation is being carried out through them. Hence a better idea is to use the macro _BV as shown below.

```
#define _BV(x) ( 1 << x )
j = num & _BV( 5 );
j = num & _BV( 3 );
num = num & ~ _BV( 3 );
```

In the last statement _BV( 3 ) would yield 00001000 and one's complement of this number would fetch 11110111.

## Bitwise OR Operator

Another important bitwise operator is the OR operator which is represented as |. The rules that govern the value of the resulting bit obtained after ORing of two bits is shown in the Truth Table shown in Figure 21.9.

| \| | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 1 |

Figure 21.9

Using the Truth Table confirm the result obtained on ORing the two operands as shown below.

```
11010000 Original bit pattern
00000111 OR mask
~~~~~~~~~~
11010111 Resulting bit pattern
```

Bitwise OR operator is usually used to put ON a particular bit in a number.

Let us consider the bit pattern 11000011. If we want to put ON bit number 3, then the OR mask to be used would be 00001000. Note that all the other bits in the mask are set to 0 and only the bit, which we want to set ON in the resulting value is set to 1. The code snippet which achieve this is given below.

```
#define _BV(x) ( 1 << x )
unsigned char num = 0xC3 ;
num = num | _BV( 3 ) ;
```

## Bitwise XOR Operator

The XOR operator is represented as ^ and is also called an Exclusive OR Operator. The OR operator returns 1, when any one of the two bits or both the bits are 1, whereas XOR returns 1 only if one of the two bits is 1. The Truth Table for the XOR operator is shown in Figure 21.10.

| ^ | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 0 |

Figure 21.10

XOR operator is used to toggle (change) a bit ON or OFF. A number XORed with another number twice gives the original number. This is shown in the following program:

```
#include <stdio.h>
int main( )
{
    unsigned char b = 0x32 ; /* Binary 00110010 */
    b = b ^ 0x0C ;
    printf ( "\n%02X", b ) ; /* this will print 0x3E */

    b = b ^ 0x0C ;
    printf ( "\n%02X", b ) ; /* this will print 0x32 */

    return 0 ;
}
```

## The showbits() Function

We have used this function quite often in this chapter. Now we have sufficient knowledge of bitwise operators and hence are in a position to understand it. The function is given below followed by brief explanation.

```
void showbits ( unsigned char n )
{
   unsigned char i, j, k, andmask ;

   for ( i = 7 ; i >= 0 ; i-- )
   {
      andmask = 1 << i ;

      k = n & andmask ;

      k == 0 ? printf ( "0" ) : printf ( "1" ) ;
   }
}
```

All that is being done in this function is, using an AND operator and a variable andmask, we are checking the status of individual bits of n. If the bit is OFF we print a 0, otherwise we print a 1.

First time through the loop, the variable andmask will contain the value 10000000, which is obtained by left-shifting 1, seven places. If the value n's most significant bit (leftmost bit) is 0, then k would contain a value 0, otherwise it would contain a non-zero value. If k contains 0, then printf() will print out 0, otherwise it will print out 1.

In the second go-around of the loop, the value of i is decremented and hence the value of andmask changes, which will now be 01000000. This checks whether the next most significant bit is 1 or 0, and prints it out accordingly. The same operation is repeated for all bits in the number.
