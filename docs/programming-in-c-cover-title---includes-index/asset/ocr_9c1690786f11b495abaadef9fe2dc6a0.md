Now, if it is checked that whether 2.0 > 0.5, it turns out to be false as 0.5 is stored as a greater value than the value of 2.0.

Now, consider that exponents are biased with the magic number 127<sub>10</sub>
2.0 is stored as: Sign Bit = 0, Exponent = 1000 0000 (128 = 1+127), Fraction = 00.....0000
0.5 is stored as: Sign Bit = 0, Exponent = 0111 1110 (126 = -1+127), Fraction = 00.....0000

It can be shown as follows:

| 2.0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
|-----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0.5 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Value | S | E | E | E | E | E | E | E | E | E | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F |
| | | \multicolumn{8}{c|}{8-bits for exponent} & \multicolumn{23}{c}{23-bits for mantissa} |

2.0 is stored as a greater value than 0.5. Hence, greater than operator will give the correct result.

# Conclusion with another example: To find storage representation of 0.4:

+   1. Convert 0.4 to binary.
+      0.4 * 2 = 0.8
+      0.8 * 2 = 1.6
+      0.6 * 2 = 1.2
+      0.2 * 2 = 0.4
+      0.4 * 2 = 0.8; this sequence repeats.
+      Therefore, 0.4 = 0.01100110011001100...
+   2. Normalize 0.0110011001100... After normalization it can be written as 1.10011001100... *2<sup>-2</sup>.
+   3. Exponent is biased with the magic number 127. Therefore, the exponent becomes -2+127=125.
+      Its binary equivalent is 0111 1101.
+      Hence, 0.4 will be stored as follows:

| 0 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| S | E | E | E | E | E | E | E | E | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F | F |
| | \multicolumn{8}{c|}{8-bits for exponent} & \multicolumn{23}{c}{23-bits for mantissa} |

# Code Snippets

Determine the output of the following code snippets. Assume that the inclusion of the required header files has been made and there is no prototyping error due to them.

```
21. main()
{
    printf("%d %d %d %d",72.072,0x72,072);
}
```

```
22. main()
{
    printf("%d %d %x %x",72,72,72);
}
```

```
23. main()
{
    printf("%d %d %d %d",72.072,0x72,072);
}
```