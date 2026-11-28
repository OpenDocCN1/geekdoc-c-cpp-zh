```
var or = a | b; // = 0b00000000_00000000_00000000_01011111
```

The result of the bitwise XOR (exclusive or) operator will include the bits which are set in exactly one operand.

```
var xor = a ^ b; // = 0b00000000_00000000_00000000_01011010
```

The result of the bitwise complement operator will include the bits which are not set in its (single) operand.

```
var complement = ~a; // = 0b11111111_11111111_11111111_11110000
```

The bitwise shift operators shift the bits in the binary representation to the left or to the right by the given number of places.

```
var shiftLeft = a << 1; // = 0b00000000_00000000_00000000_00011110
```

```
var shiftRight = a >> 1; // = 0b00000000_00000000_00000000_00000111
```

The bits which move past the end, do not wrap around to the other side. Hence, if we shifted any value far enough to the left or to the right, the result will be 0.

```
var multiShift = 0b00000000_00000000_00000000_00000001;
for (int i = 0; i < 32; i++)
{
    multiShift = multiShift << 1;
}
```

However, if we use the second operand to shift the bits by the same number of places in a single step, the result won't be the same.

```
var singleShift = 0b1 << 32; // = 0b1
```

To understand this behavior, we must look at how the operator is defined.

Before shifting the bits, the second operand will be normalized to the bit length of the first operand with the modulo operation, i.e. by calculating the remainder of dividing the second operand by the bit length of the first operand. In our example, the first operand is a 32-bit number, hence 32 % 32 = 0. The number will be shifted left by 0 places, not 32.