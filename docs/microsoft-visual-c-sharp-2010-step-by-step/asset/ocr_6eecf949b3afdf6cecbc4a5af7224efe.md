Note Some older programs used int types to try to save memory. Such programs typically date back to when the size of computer memory was measured in kilobytes rather than the gigabytes available these days and memory was at an absolute premium. A single int holds 32 bits, each of which can be 1 or 0. In some cases, programmers assigned 1 to indicate the value true and 0 to indicate false and then employed an int as a set of Boolean values.

C# provides a set of operators that you can use to access and manipulate the individual bits in an int. These operators are

+   **The NOT (~) operator** This is a unary operator that performs a bitwise complement. For example, if you take the 8-bit value 11001100 (204 decimal) and apply the ~ operator to it, you obtain the result 00110011 (51 decimal)—all the 1s in the original value become 0s, and all the 0s become 1s.

+   **The left-shift (<<) operator** This is a binary operator that performs a left shift. The expression 204 << 2 returns the value 48. (In binary, 204 decimal is 11001100, and left-shifting it by two places yields 00110000, or 48 decimal.) The far-left bits are discarded, and zeros are introduced from the right. There is a corresponding right-shift operator >>.

+   **The OR (|) operator** This is a binary operator that performs a bitwise OR operation, returning a value containing a 1 in each position in which either of the operands has a 1. For example, the expression 204 | 24 has the value 220 (204 is 11001100, 24 is 00011000, and 220 is 11011100).

+   **The AND (&) operator** This operator performs a bitwise AND operation. AND is similar to the bitwise OR operator, except that it returns a value containing a 1 in each position where both of the operands have a 1. So 204 & 20 is 8 (204 is 11001100, 24 is 00011000, and 8 is 00001000).

+   **The XOR (^) operator** This operator performs a bitwise exclusive OR operation, returning a 1 in each bit where there is a 1 in one operand or the other but not both. (Two 0s yield a 0—this is the “exclusive” part of the operator.) So 204 ^ 24 is 212 (11001100 ^ 00011000 is 11010100).

You can use these operators together to determine the values of the individual bits in an int. As an example, the following expression uses the left-shift (<) and bitwise AND (&) operators to determine whether the sixth bit of the int named bits is set to 0 or 1:

```
(bits & (1 << 6)) != 0
```

Suppose the bits variable contains the decimal value 42. In binary, this is 00101010. The decimal value 1 is 00000001 in binary, so the expression 1 << 6 has the value 00100000. In binary, the expression bits & (1 << 6) is 00101010 & 00100000, and the value of this expression is binary 00100000, which is non-zero. If the variable bits contains the value 65, or binary 01000001, the value of the expression is 01000001 & 00100000, which yields the binary result 00000000, or zero.