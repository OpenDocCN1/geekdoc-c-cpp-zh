```
byte[] b = new byte[] { -1, -1, -1, -1 };
int result = 0;
for (int i = 0; i < 4; i++) {
    result = ((result << 8) | (b[i] & 0xFF));
}
```

# Exceptions

NUM01-EX0: Bitwise operations may be used to construct constant expressions.

```
int limit = 1 << 17 - 1; // 2^17 - 1 = 131071
```

Nevertheless, as a matter of style, it is preferable to replace such constant expressions with the equivalent hexadecimal constants.

```
int limit = 0x1FFFF; // 2^17 - 1 = 131071
```

NUM01-EX1: Data that is normally treated arithmetically may be treated with bitwise operations for the purpose of serialization or deserialization. This is often required for reading or writing the data from a file or network socket. Bitwise operations are also permitted when reading or writing the data from a tightly packed data structure of bytes.

```
int value = /* interesting value */
Byte[] bytes = new Byte[4];
for (int i = 0; i < bytes.length; i++) {
    bytes[i] = value >> (i*8) & 0xFF;
}
/* bytes[] now has same bit representation as value */
```

# Risk Assessment

Performing bitwise manipulation and arithmetic operations on the same variable obscures the programmer's intentions and reduces readability. This, in turn, makes it more difficult for a security auditor or maintainer to determine which checks must be performed to eliminate security flaws and ensure data integrity. For instance, overflow checks are critical for numeric types that undergo arithmetic operations but less critical for numeric types that undergo bitwise operations.