# Utility of | Operator:

Bitwise OR operator is usually used to put ON a particular bit in a number.

Let us consider the bit pattern 11000011. If we want to put ON bit number 3, then the OR mask to be used would be 00001000. Note that all the other bits in the mask are set to 0 and only the bit, which we want to set ON in the resulting value is set to 1. The code snippet which will achieve this is given below.

```
void main( )
{
    unsigned char num = 0xC3 ;
    num = num | BV( 3 ) ;
}
```

# Utility of ^ Operator:

XOR operator is used to toggle (change) a bit ON or OFF. A number XORed with another number twice gives the original number. This is shown in the following program:

```
# include <stdio.h>
int main( )
{
    unsigned char b = 0x32 ; /* Binary 00110010 */
    b = b ^ 0x0C ;
    printf ( "%#02x\n", b ) ; /* this will print 0x3E */
    b = b ^ 0x0C ;
    printf ( "%#02x\n", b ) ; /* this will print 0x32 */
    return 0 ;
}
```

# The showbits( ) Function

We have used this function quite often in this chapter. Now we have sufficient knowledge of bitwise operators and hence are in a position to understand it. The function is given below followed by brief explanation.

```
void showbits ( unsigned char n )
{
    int i ;
    unsigned char k, andmask ;
    for ( i = 7 ; i >= 0 ; i-- )
    {

```