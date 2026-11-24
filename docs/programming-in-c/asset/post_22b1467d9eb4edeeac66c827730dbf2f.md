
## Algorithm 1

- Step 1: Store the decimal number in integer variable *num*.
- Step 2: Declare an array of size 8 to store 8 bits
- Step 3: for (i = 0 ; i <= 7 ; i ++ )
{
         b[i] = num % 2 ;
         num = num / 2 ;
}

Let us convert 19 using the algorithm to confirm.

- Step 1   b[0] = 19 % 2 = 1
- Step 2   b[1] = 9 % 2 = 1
- Step 3   b[2] = 4 % 2 = 0
- Step 4   b[3] = 2 % 2 = 0
- Step 5   b[4] = 1 % 2 = 1
- Step 6   b[5] = 0 % 2 = 0
- Step 7   b[6] = 0 % 2 = 0

Therefore 19 = 0010011

b[0] = LSB
b[7] = MSB

Now we can understand all the bit-wise operations easily.

In software, we organize the digits byte-wise, but the hardware handles it bit-wise. Therefore bit-wise operators are very useful for directly interacting with the hardware. However, when we do programming we will be using decimal numbers. The bit-wise operator recognizes the number, carries out the bit-wise operation and gives the result in decimal numbers. To check whether the operation is correct, we have to convert the operand and the result to bits using Algorithm 1 and then see whether it is correct. This is only required initially till we gain confidence, and may not be necessary later on. Although bit-wise operators manipulate the bits, they understand the decimal, octal and hexadecimal numbers and carry out the operation at one go.

## HEXADECIMAL AND OCTAL REPRESENTATION

If we use decimal numbers, we have to convert them to binary format using the Algorithm 1. Let us use hexadecimal or octal numbers for understanding the use of the *bit-wise* operator since it will be easy for us to convert them to binary form and vice versa. We have to specify the operand in the hex or octal number system, and the result will also be in the same system. Since integers are represented as 16 bit numbers, we can consider integer as 4 hexadecimal numbers each of width 4 bits.

Let us take a decimal number 6666, use a program to convert it into binary form and print out its equivalent octal and hexadecimal numbers. We have to use Algorithm 1 for conversion from decimal to binary. Hex and octal numbers can be directly printed. The program is given below.

```
/*Example E115x*/
/* to convert decimal to binary, octal and hexadecimal*/
#include <stdio.h>
int b[16], i; /*global variables*/
int main()
{
    int num=6666;
    void convert( int num);
    convert(num);
    printf("\n16 bit binary number equal to %d\n", num);
    for (i=15; i>=0; i--)
    printf("%d", b[i]);
    printf("\nEquivalent hexadecimal number%x", num);
    printf("\nEquivalent octal number%o", num);
}
void convert(int a)
{
    for (i=0; i<=15; i++)
    {
        b[i]=a%2;
        a= a/2;
    }
}
```

```
Result of program
16 bit binary number equal to 6666
0001101000001010
equivalent hexadecimal number
1a0a
Equivalent octal number
15012
```

What do you notice? The hexadecimal number groups 4 bits each from the left and gives an equivalent hexadecimal of the 4 bits before the number is printed. For instance, the first four bits (from LSB) are 1010 whose equivalent hex number is A or a. Similarly, the other three groups of 4 bits are converted to hex. Thus we have 4 digits of hexadecimal numbers for the 16 bit binary number.

Similarly, the 16 bit binary number is grouped into 3 bits each from the LSB. Therefore 6 octal numbers will be printed. The last group contains only the MSB. It can only be 0 or 1. The other numbers could be from 0 to 7. Therefore it is easy to convert octal numbers to binary form. In this case since MSB is zero, it is omitted and there are only 5 digits in the octal representation.

Let us also analyze the program. This program uses new concepts. An integer array of size 16 is declared as a global array b[16]. The function main passes num to convert. In convert, the binary conversion is completed and stored in array b[0] to b[15]. If we print straightaway, we will get b[0] on the left. To print b[15] on the left most side, we print b[15] first in the for loop in main. Although the function convert does not pass any value, the array is known because it is a global array. We have passed indirectly the array through global variable.

## BIT-WISE OPERATORS

Now using examples, let us see the operation of bit-wise operators in detail.

### One's Complement Operator

It changes 1 to 0 & 0 to 1, if x = 1100, ~x = 0011.

The usage is as follows

```
Let us declare I, J as integers ;
I = 6666 ;
J = ~I ;
```

Let us make a table for one's complement of octal numbers

| Octal number | Binary | Complement in binary | in Octal |
| :--- | :--- | :--- | :--- |
| 0 | 000 | 111 | 7 |
| 1 | 001 | 110 | 6 |
| 2 | 010 | 101 | 5 |
| 3 | 011 | 100 | 4 |
| 4 | 100 | 011 | 3 |
| 5 | 101 | 010 | 2 |
| 6 | 110 | 001 | 1 |
| 7 | 111 | 000 | 0 |

Therefore, we can write one's complements from this table.

```
j = ~i
i = 015012
j = 762765
```

This can be used for encryption of information for security purposes.

### Right Shift Operator

```
unsigned int i, j ;
j = i >> 2 ;
```

Here the bits in i will be shifted 2 places to the right and stored in j.

If we write i >> 6 ; the bits will be shifted right by 6 places. What happens to the left most bits? They will all be filled with zeros.

Now i = 6666 in hex will be 1A0A
Let j = i >> 4 ;
The bits will be shifted by 4 places.
Therefore, j = 01A0
i = 015012 in octal
if j = i >> 3 then
j = 001501

### Left Shift Operator

j = i << p
will shift i by p bits and store it in j.
What happens to the right most bits shifted? Zeros will be inserted whenever a bit is shifted.
i = 015012 /* octal number */
j = i << 3 ;
Their result will be 150120
i = 1A0A ; /* hexadecimal number */
j = i << 4 ;
the shifted number will be
A0A0
Shifting again by 4 bits will give 0A00
Check by shifting the octal number 150120 to the left by 3 bits. The result will be 501200.
Find out the reason yourself.

### And Operator

It compares two bits, and if both are 1, the output is 1, otherwise zero. This can be used to mask some sets of bits. Assuming that we want to check only the 16th bit in the 16-bit word of a number, we can carry out AND of the number and word with the 16th bit 1 and all other 15 bits 0. When you AND it the 15 bits will be 0 and 16th bit will be a 0 or 1, depending on the number.
Remember to use a single &. We know && stands for logical AND.
This will operate on 2 operands.
Let us have a = 015012 octal
b = 177777
c = a & b will provide an output of c = 015012 octal. Verify by converting into bits.
a = 1A0A hexadecimal
b = 0000
c = a & b will produce c = 0000 hexadecimal because b is all zeros.

### OR Operator

This is also a binary operator. The output of OR operator will be 0 if both the inputs are 0, and 1 otherwise.

```
Let a = 015012 octal
b = 000000
c = a | b will produce c = 015012 octal
let a = 015012 octal
b = 177777 octal
c = a | b will produce c = 177777 octal.
```

This is because b is all ones and hence a | b will automatically produce all 1s even without looking at a.

When b is all zero, the output will be 1 wherever a is 1. Therefore, the output will be the same as a.

### Exclusive OR Operator

Only when one of the two operands is 1 do we get the output of exclusive OR as 1; otherwise the output will be 0.

```
a = 1A0A hex
= 0001101000001010
let b = 1111111111111111 = FFFF hex
a ^ b = 1110010111110101 = E5F5 hex
let c = 0000000000000000 = 0000 hex
a ^ c = 0001101000001010 = 1A0A hex
b^c = FFFF hex
```

## CASE STUDY: Encrypting Selected Bits

Let us look at a case study involving bit-wise operations.

Write a program that will convert selected bits of a number to 1 and leave the rest unchanged.

### Algorithm 2

- Step 1 – Get the number num
- Step 2 – Get the bit_from & bit_to, which will be changed to 1 . Note: LSB = 1 MSB = 16
- Step 3 – Convert the number with MSB = b[15], b[0] = LSB
- Step 4 – Change the bits to 1 at the chosen places and leave it as it is, at other places

The program is given below:

```
/*Example E11x6*/
/* to convert selected bits of a given number
to 1 and leave the rest as they are*/
#include <stdio.h>
