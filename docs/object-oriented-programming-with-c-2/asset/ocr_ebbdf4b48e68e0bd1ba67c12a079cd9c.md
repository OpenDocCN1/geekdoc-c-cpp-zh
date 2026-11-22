| Bit1 | Bit2 | Bit1 ^ Bit2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

# EXAMPLE

```
int a = 4, b = 5;
Binary equivalent of a 0000 0000 0000 0100
Binary equivalent of b 0000 0000 0000 0101
a ^ b             0000 0000 0000 0001
```

The bitwise exclusive OR operator is used to toggle bits.

# Bitwise left shift ( << )

The bitwise left shift operator is used to shift the given number of bits of an integer towards left. The vacant positions on the right of the integer would be filled with zeros. The general syntax of its usage is as follows:

```
operand << n
```

where n is the number of bits of operand to be shifted towards left.

# EXAMPLE

```
int a = 5;
Binary equivalent of a 0000 0000 0000 0101
a << 4            0000 0000 0101 0000
```

Note: Shifting an unsigned integer to left by n bits has the effect of multiplying the integer by 2 to the power of n.

# Bitwise right shift ( >> )

The bitwise right shift operator is used to shift the given number of bits of an integer towards right. The vacant positions on the left of the integer would be filled with zeros. The general syntax of its usage is as follows:

```
operand >> n
```

where n is the number of bits of operand to be shifted towards right.

# EXAMPLE

```
int a = 5;
Binary equivalent of a 0000 0000 0000 0101
a >> 2            0000 0000 0000 0001
```

Note: Shifting an unsigned integer to right by n bits has the effect of dividing the integer by 2 to the power of n.

# Bitwise complement (~)

The bitwise complement operator is used to invert the bits of an integer, that is, it replaces all ones by zeros and all zeros by ones of an integer.