
Bitwise OR ('|') in C (or any other language) operates on the binary representations of integers. It compares each bit of the first operand to the corresponding bit of the second operand. If either bit is 1, the corresponding result bit is set to 1. Only if both bits are 0, the result bit is set to 0.

Here is the truth table for the bitwise OR operation:

| Operand 1 (Bit A) | Operand 2 (Bit B) | A \| B (Result) |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

For instance, if you were to perform a bitwise OR operation on two integers 12 and 13:

```
int a = 12; // In binary: 1100
int b = 13; // In binary: 1101
int result = a | b; // Result: 1101 (in binary), which is 13 in decimal.
```

In this case, the bitwise OR operation would compare the binary bits from `a` and `b` and give the result. The operation is performed on each corresponding pair of bits, and the result is a binary number that represents the decimal number 13, as demonstrated above.

### Bitwise XOR ('^'):

Bitwise XOR ('^') in C (or any other language) operates on the binary representations of integers. It compares each bit of the first operand to the corresponding bit of the second operand. If the bits are different, the corresponding result bit is set to 1. If the bits are the same, the result bit is set to 0.

Here is the truth table for the bitwise XOR operation:

| Operand 1 (Bit A) | Operand 2 (Bit B) | A ^ B (Result) |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

For instance, if you were to perform a bitwise XOR operation on two integers 12 and 13:

```
int a = 12; // In binary: 1100
int b = 13; // In binary: 1101
int result = a ^ b; // Result: 0001 (in binary), which is 1 in decimal.
```

In this case, the operation XOR would compare the binary bits from `a` and `b` and give the result. The operation is performed on each corresponding pair of bits, and the result is a binary number that represents the decimal number 1, as demonstrated above.

### Bitwise NOT (~):

Bitwise NOT (~) in C (or any other language) operates on the binary representation of an integer. It flips each bit of the operand. If a bit is 1, it becomes 0. If a bit is 0, it becomes 1.

Here is the truth table for the bitwise NOT operation:

| Operand (Bit A) | ~A (Result) |
|---|---|
| 0 | 1 |
| 1 | 0 |

For instance, if you were to perform a bitwise NOT operation on an integer 12:

```
int a = 12; // In binary: 1100
int result = ~a; // Result: 0011 (in binary for a 4-bit system), which is 3 in decimal.
```

However, keep in mind that integers in C are typically represented using more than 4 bits. In a 32-bit system, the integer 12 is actually represented as `00000000000000000000000000001100`, and the result of `~a` would be `11111111111111111111111111110011`, which is -13 in decimal, because the most significant bit is used for sign (1 means negative in a two's complement representation, which is usually used in modern computers).

So, for actual C code, the `~a` operation for `a = 12` would give `-13`.

### Left shift (<<):

The left shift (<<) operator in C (or any other language) operates on the binary representation of an integer. It shifts each bit of the operand to the left by the specified number of positions. Zeroes are filled in from the right, and the leftmost bits that 'fall off' are discarded.

Here is an example of the bitwise left shift operation:

```
int a = 3; // In binary: 00000011
int result = a << 2; // Result: 00001100 (in binary), which is 12 in decimal.
```

In this case, the `<<` operator moves each bit in the binary representation of `a` two positions to the left. Two zeros are added from the right, and the two leftmost bits are dropped.

Here's another example:

```
int b = 5; // In binary: 00000101
int result2 = b << 3; // Result: 00101000 (in binary), which is 40 in decimal.
```

In this case, the `<<` operator moves each bit in the binary representation of `b` three positions to the left. Three zeros are added from the right, and the three leftmost bits are dropped.

### Right shift (`>>`):

The right shift (`>>`) operator in C operates on the binary representation of an integer. It shifts each bit of the operand to the right by the specified number of positions. The bits that 'fall off' to the right are discarded.

If the number is an unsigned integer, zeros are filled in from the left. If the number is a signed integer, the sign bit (i.e., the leftmost bit) is used to fill in from the left. This is called sign extension and it preserves the sign of the number when bits are shifted.

Here's an example of right shift with a positive number:

```
int a = 12; // In binary: 00001100
int result = a >> 2; // Result: 00000011 (in binary), which is 3 in decimal.
```

In this case, the `>>` operator moves each bit in the binary representation of `a` two positions to the right. Two zeros are added from the left because `a` is a positive number, and the two rightmost bits are dropped.

And an example with a negative number:

```
int b = -12; // In binary: 11110100 (assuming 8-bit two's complement representation)
int result2 = b >> 2; // Result: 11111101 (in binary), which is -3 in decimal (again, under 8-bit two's complement representation).
```

In this case, the `>>` operator moves each bit in the binary representation of `b` two positions to the right. Since `b` is negative and represented in two's complement form, ones are added from the left (sign extension), and the two rightmost bits are dropped. This preserves the negative sign of the number.

## Setting a Bit

To set a bit (change it to 1), you can use the bitwise OR operator with a mask that has a 1 in the position of the bit you want to set. Here's an example:

```
unsigned int x = 0;    // Binary: 0000 0000
x = x | (1 << 3);      // Binary: 0000 1000

// To set the 3rd bit, we perform the following steps:
// 1. (1 << 3) shifts 1 three positions to the left, resulting in 0000 1000.
// 2. x | (1 << 3) performs a bitwise OR operation between x and the shifted value.
//    This sets the 3rd bit of x to 1 while leaving other bits unchanged.
// Binary: 0000 0000 OR
//         0000 1000
//         ---------
//         0000 1000
```

In the given code, we have a variable `x` initially assigned the value `0`, which in binary is `0000 0000`.

The line `x = x | (1 << 3);` performs the bitwise OR operation to set the third bit of `x`. Here's the step-by-step process:

- 1. `(1 << 3)` shifts `1` three positions to the left, resulting in `0000 1000`, which is a mask with a `1` only in the third bit.
- 2. `x | (1 << 3)` performs the bitwise OR operation between `x` and the shifted value. This operation sets the third bit of `x` to `1` while leaving other bits unchanged.

After executing `x = x | (1 << 3);`, the value of `x` becomes `8`, as shown in the binary representation `0000 1000`.

Therefore, the third bit of `x` has been successfully set to `1`.

## Clearing a Bit

To clear a bit (change it to 0), you can use the bitwise AND operator with a mask that has a 0 in the position of the bit you want to clear. Here's an example:

```
unsigned int x = 9;    // Binary: 0000 1001
x = x & ~(1 << 3);     // Binary: 0000 0001

// To clear the 3rd bit, we perform the following steps:
// 1. (1 << 3) shifts 1 three positions to the left, resulting in 0000 1000.
// 2. ~(1 << 3) performs a bitwise NOT operation, flipping all bits of the shifted value. Result: 1111 0111.
// 3. x & ~(1 << 3) performs a bitwise AND operation between x and the complement of the shifted value.
//    This clears the 3rd bit of x while leaving other bits unchanged.
// Binary: 0000 1001 AND
//         1111 0111
//         ---------
//         0000 0001
```

In the given code, we have a variable `x` initially assigned the value `9`, which in binary is `0000 1001`.

The line `x = x & ~(1 << 3);` performs the bitwise AND operation to clear the third bit of `x`. Here's the step-by-step process:

- 1. `(1 << 3)` shifts `1` three positions to the left, resulting in `0000 1000`, which is a mask with a `1` only in the third bit.
- 2. `~(1 << 3)` performs a bitwise NOT operation on the mask, inverting all the bits except the third bit. The result is `1111 0111`.
- 3. `x &= ~(1 << 3)` performs the bitwise AND operation between `x` and the complemented mask. This operation clears the third bit of `x` while leaving other bits unchanged.

After executing `x = x & ~(1 << 3);`, the value of `x` becomes `1`, as shown in the binary representation `0000 0001`. Therefore, the third bit of `x` has been successfully cleared.

## Toggling a Bit

To toggle a bit (change it from 0 to 1 or from 1 to 0), you can use the bitwise XOR operator with a mask that has a 1 in the position of the bit you want to toggle. Here's an example:

```
unsigned int x = 9;    // Binary: 0000 1001
x = x ^ (1 << 3);    // Binary: 0000 0001

// To toggle the 3rd bit, we perform the following steps:
// 1. (1 << 3) shifts 1 three positions to the left, resulting in 0000 1000.
// 2. x ^= (1 << 3) performs a bitwise XOR operation between x and the shifted value.
// This toggles the 3rd bit of x, leaving other bits unchanged.
// Binary: 0000 1001 XOR
// 0000 1000
// ----------------
// 0000 0001
```

In the given code, we have a variable `x` initially assigned the value `9`, which in binary is `0000 1001`.

The line `x = x ^ (1 << 3);` performs the bitwise XOR operation to toggle the third bit of `x`. Here's the step-by-step process:

- 1. `(1 << 3)` shifts `1` three positions to the left, resulting in `0000 1000`, which is a mask with a `1` only in the third bit.
- 2. `x ^= (1 << 3)` performs the bitwise XOR operation between `x` and the shifted value. This operation toggles the third bit of `x`, leaving other bits unchanged.
