11111111 11111111 11111111 10000000

The sign extension in this case preserves the value (SCHAR_MIN, or -128).

The data can be recovered using the appropriate cast:

```
si = (unsigned char) sc;
```

But this assumes that the programmer intentionally truncated to an integer size that was too small to represent this value. Doing so is not a recommended practice and is presumably an error.

# Addition

Addition can be used to add two arithmetic operands or a pointer and an integer. If both operands are of arithmetic type, the usual arithmetic conversions are performed on them. The result of the binary + operator is the sum of the operands.

Incrementing is equivalent to adding 1. When an expression that has integer type is added to a pointer, the result is a pointer.

This is called pointer arithmetic and is not covered in this chapter.

The result of adding two integers can always be represented using 1 more bit than the width of the larger of the two operands. For example, assuming an 8-bit two's complement signed char type, the minimum value of SCHAR_MIN is -128. For this implementation, SCHAR_MIN + SCHAR_MIN = -256, which can be represented as a 9-bit two's complement value. Consequently, the result of any integer operation can be represented in any type with a width greater than the width of the larger addend.

Integer addition can cause an overflow or wraparound if the resulting value cannot be represented in the number of bits allocated to the integer's representation.

The x86-32 instruction set includes an add instruction that takes the form add destination,source. This instruction adds the first (destination) operand to the second (source) operand and stores the result in the destination operand. The destination operand can be a register or memory location, and the source operand can be an immediate, register, or memory location. For example, add ax,bx adds the 16-bit bx register to the 16-bit ax register and leaves the sum in the ax register [Intel 2010].

Signed and unsigned addition overflow conditions resulting from an addition operation are detected and reported on x86-32. x86-42 instructions, including the add instruction, set flags in the flags register, as shown in Figure 5.6.

![](bbox=[0.25, 0.49, 0.75, 0.7])

(Figure 5.6. Layout of the flags register for x86-32)

The two's complement system has the advantage of not requiring that the addition and subtraction circuitry examine the signs of the operands to determine whether to add or subtract. This means that, for two's complement architectures such as x86-32, a single instruction serves to add and subtract both signed and unsigned values. Consequently, the add instruction evaluates the result for both signed and unsigned operands and sets the OF and CF to indicate an overflow or carry in the signed or unsigned result respectively. Although each addition operation sets both the OF and CF, the OF has no meaning after an unsigned addition, and the CF has no meaning after a signed addition.

The Microsoft Visual C++ compiler, for example, generates the following instructions for the addition of the two signed int values si1 and si2:

int values si1 and si2:

Click here to view code image

```
1  si1 + si2
2  mov eax, dword ptr [si1]
3  add eax, dword ptr [si2]
```

and exactly the same instructions for the addition of the two unsigned int values ui1 and ui2:

Click here to view code image