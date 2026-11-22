| X | Y | x | y (OR) | X & y (AND) | X ^ y (XOR) |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 |

Now, let's study about another category of operators that also work on bit level as Bitwise operators do in the next subsection.

# Shift Operators

Shift operators are used to shift the bit pattern to either the left or right of the operand, wherein the operand is an integral value. C++ supports the right shift (>>) and left shift (<<) operators. The syntax to use the shift operator is as follows:

```
operand >> value // syntax for right shift
operand << value // syntax for left shift
```

In the preceding syntaxes, Operand refers to the number whose bits have to be shifted, and value is the number by which the bits of the operand will be shifted. If you perform left shift operation on an operand, then the bits are removed from the left side of its binary representation and corresponding 0's are added from the right side.

For example, if you have a number n whose binary representation is 0000 0000 0000 1010 and you have to perform left shift on this operand by 5, then the resultant binary representation of n will be 0000 0000 0000 1010 0000. The effect of shifting a variable to the left by one bit position is equivalent to multiplying the value by 2. If the initial value of n is 5, then shifting it by 5 bit position yields 5*32=160.

You have done left shift on n; right shifting can also be performed on n. In case of right shift, the effect of shifting a variable to the right by one bit position is equivalent to dividing the value by 2. For example, 16 >> 2 shifts the number 16 right by two binary places, which is same as dividing it by 4, so the result of 16 >> 2 is 4. Listing 19 shows the use of the >> (right shift) operator in the RightShiftEx.cpp file (you can find the RightShiftEx.cpp file on the CD in the code/chapter 2 folder):

# Listing 19: Using the Right Shift Operator

```
#include <iostream.h>
int main()
{
   int x;
   x = 15;
   cout<<"The value of x is: "<<x<<endl;
   cout<<"The value of right shifted 2 times x variable is: "<<x<<endl;
   return 0;
}
```