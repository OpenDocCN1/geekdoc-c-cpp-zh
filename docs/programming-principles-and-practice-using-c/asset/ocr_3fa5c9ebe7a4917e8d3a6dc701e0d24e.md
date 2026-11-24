You might find the inclusion of “exclusive or” (A, sometimes called “xor”) as a fundamental operation odd. However, that’s the essential operation in much graphics and encryption code.

The compiler won’t confuse a bitwise logical << for an output operator, but you might. To avoid confusion, remember that an output operator takes an ostream as its left-hand operand, whereas a bitwise logical operator takes an integer as its left-hand operand.

Note that & differs from && and | differs from || by operating individually on every bit of its operands (§A.5.5), producing a result with as many bits as its operands. In contrast, && and || just return true or false.

Let’s try a couple of examples. We usually express bit patterns using hexadecimal notation. For a half byte (4 bits) we have

| Hex | Bits | Hex | Bits |
|---|---|---|---|
| 0x0 | 0000 | 0x8 | 1000 |
| 0x1 | 0001 | 0x9 | 1001 |
| 0x2 | 0010 | 0xa | 1010 |
| 0x3 | 0011 | 0xb | 1011 |
| 0x4 | 0100 | 0xc | 1100 |
| 0x5 | 0101 | 0xd | 1101 |
| 0x6 | 0110 | 0xe | 1110 |
| 0x7 | 0111 | 0xf | 1111 |

For numbers up to 9 we could have used decimal, but using hexadecimal helps us to remember that we are thinking about bit patterns. For bytes and words, hexadecimal becomes really useful. The bits in a byte can be expressed as two hexadecimal digits. For example:

| Hex byte | Bits |
|---|---|
| 0x00 | 0000 0000 |
| 0x0f | 0000 1111 |
| 0xf0 | 1111 0000 |
| 0xff | 1111 1111 |
| 0xaa | 1010 1010 |
| 0x55 | 0101 0101 |