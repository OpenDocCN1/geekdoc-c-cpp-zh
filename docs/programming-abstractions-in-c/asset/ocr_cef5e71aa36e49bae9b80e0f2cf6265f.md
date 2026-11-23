# Bitwise operators

In order to write code that works with arrays of bits stored in this tightly packed form, you need to learn how to use the low-level operators that C++ provides for manipulating the bits in a memory word. These operators, which are listed in Table 18-2, are called bitwise operators. They take values of any scalar type and interpret them as sequences of bits that correspond to their underlying representation at the hardware level.

To illustrate the behavior of the bitwise operators, let's consider a specific example. Suppose that the variables x and y have been declared as follows on a machine where the data type short requires 16 bits:

```
unsigned short x = 0x002A;
unsigned short y = 0xFFF3;
```

If you convert the initial values from hexadecimal to binary as described in Chapter 11, you can easily determine that the bit patterns for the variables x and y look like this:

```
x 0000 0000 0000 0010 1010 10
y 1111 1111 1111 1111 0000 11
```

The &, |, and ^ operators each apply the logical operation specified in Table 18-2 to each bit position in the operand words. The & operator, for example, produces a result that has a 1 bit only in positions in which both operands have 1 bits. Thus, if you apply the & operator to the bit patterns in x and y, you get this result:

```
x & y 0000 0000 0000 0010 0000 10
```

| Expression | Description |
| :--- | :--- |
| x & y | Logical AND. The result has a 1 bit in positions where both x and y have 1 bits. |
| x | y | Logical OR. The result has a 1 bit in positions where either x or y has a 1 bit. |
| x ^ y | Logical XOR. The result has a 1 bit in positions where the bits in x and y differ. |
| ~x | Logical NOT. The result has a 1 bit where x has a 0 bit, and vice versa. |
| x << n | Left shift. The bits in x are shifted left n bit positions. |
| x >> n | Right shift. The bits in x are shifted right n bit positions. |