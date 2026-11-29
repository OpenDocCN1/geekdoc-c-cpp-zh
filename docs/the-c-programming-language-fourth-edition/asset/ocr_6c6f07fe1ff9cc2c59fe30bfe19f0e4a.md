Integer literals come in three guises: decimal, octal, and hexadecimal. Decimal literals are the most commonly used and look as you would expect them to:

```
7
```

```
1234 976 12345678901234567890
```

The compiler ought to warm about literals that are too long to represent, but an error is only guaranteed for {} initializers (§6.3.5).

A literal starting with zero followed by x or X (0x or 0X) is a hexadecimal (base 16) number. A literal starting with zero but not followed by x or X is an octal (base 8) number. For example: Decimal Octal

# Hexadecimal

```
0
```

```
0x0
```

```
ptg10564057
```

```
2
```

```
02
```

```
0x2
```

```
63 077
```

```
0x3f
```

```
83 0123
```

```
0x63
```

The letters a, b, c, d, e, and f, or their uppercase equivalents, are used to represent 10, 11, 12, 13, 14, and 15, respectively. Octal and hexadecimal