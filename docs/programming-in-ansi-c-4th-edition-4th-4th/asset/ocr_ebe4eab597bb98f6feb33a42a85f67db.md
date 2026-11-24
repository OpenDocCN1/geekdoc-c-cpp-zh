| Format | Output |
| :--- | :--- |
| `printf("%d", 9876)` | 9 8 7 6 |
| `printf("%6d", 9876)` |   9 8 7 6 |
| `printf("%2d", 9876)` | 9 8 7 6 |
| `printf("%-6d", 9876)` | 9 8 7 6   |
| `printf("%06d", 9876)` | 0 0 9 8 7 6 |

It is possible to force the printing to be left-justified by placing a minus sign directly after the % character, as shown in the fourth example above. It is also possible to pad with zeroes, the leading blanks by placing a zero (0) before the field width specifier as in the last item above. The minus (-) and zero (0) are known as flags.

Long integers may be printed by specifying ld in the place of d in the format specification. Similarly, we may use hd for printing short integers.

# Example 4.9 The program in Fig. 4.9 illustrates the output of integer numbers under various formats.

```
Program
main()
{
    int m = 12345;
    long n = 987654;
    printf("%d\n", m);
    printf("%10d\n", m);
    printf("%010d\n", m);
    printf("%-10d\n", m);
    printf("%10ld\n", n);
    printf("%10ld\n", -n);
}
Output
12345
    12345
0000012345
12345
   987654
 - 987654
```

![](bbox=[0.2, 0.78, 0.4, 0.81])

# Output of Real Numbers

The output of a real number may be displayed in decimal notation using the following format specification:

# % w.p f

The integer w indicates the minimum number of positions that are to be used for the display of the value and the integer p indicates the number of digits to be displayed after the decimal point (precision). The value, when displayed, is rounded to p decimal places and printed right-justified in the field of w columns. Leading blanks and trailing zeros will appear as necessary. The default precision is 6 decimal places. Negative numbers will be printed with the minus sign. The number will be displayed in the field of w columns.

We can also display a real number in exponential notation by using the specification:

# % w.p e

The display takes the form

```
[-] m.nnnnE ± xx
```

where the length of the string of n's is specified by the precision p. The default precision is 6. The field width w should satisfy the condition

```
w ≥ p+7
```

The value will be rounded off and printed right justified in the field of w columns. Padding the leading blanks with zeros and printing with left-justification are also possible by using flags 0 or – before the field width specifier w.

The following examples illustrate the output of the number y = 98.7654 under different format specifications

| Format | Output |
| :--- | :--- |
| `printf("%7.4f", y)` | 9 8 . 7 6 5 4 |
| `printf("%7.2f", y)` |   9 8 . 7 7 |
| `printf("%-7.2f", y)` | 9 8 . 7 7   |
| `printf("%f", y)` | 9 8 . 7 6 5 4 |
| `printf("%10.2e", y)` |   9 . 8 8 E + 0 1 |
| `printf("%-11.4e", y)` | - 9 . 8 7 6 5 4 E + 0 1 |
| `printf("%-10.2e", y)` | 9 . 8 8 E + 0 1   |
| `printf("%e", y)` | 9 . 8 7 6 5 4 E + 0 1 |

Some systems also support a special field specification character that lets the user define the field size at run time. This takes the following form:

```
printf("%*.*f", width, precision, number);
```