| Placeholder | Used for Output of | Example | Output |
|---|---|---|---|
| %c | a single character | printf("%c%c%c\n", 'a', '\\n', 'b'); | a b |
| %s | a string | printf("%s%s\n", "Hi, how are you?") | Hi, how are you? |
| %d | an integer (in base 10) | printf("%d\n", 43); | 43 |
| %o | an integer (in base 8) | printf("%o\n", 43); | 53 |
| %x | an integer (in base 16) | printf("%x\n", 43); | 2b |
| %f | a floating-point number | printf("%f\n", 81.97); | 81.970000 |
| %e | a floating-point number in scientific notation | printf("%e\n", 81.97); | 8.197000e+01 |
| %E | a floating-point number in scientific notation | printf("%E\n", 81.97); | 8.197000E+01 |
| %% | a single % sign | printf("%d%%\n", 10); | 10% |

minimum-sized field that will accommodate the value. In the display of a floating-point value, you may specify both the total field width and the number of decimal digits to the right of the decimal point. The value will be rounded or padded with trailing zeros as necessary to comply with the prescribed precision. You should note that a decimal point occupies a full column of a field, and the precision specification can be used with or without a total field width. Table 11.3 gives examples of field-width use in format strings. In the “Output Produced” column, an individual blank is represented by the symbol □ for clarity.

# File Pointer Variables

We saw in Chapter 6 that before using a nonstandard text file for input or output, we must declare a file pointer variable and give it a value, allowing us to access the desired file. The system must prepare the file for input or output before permitting access. This preparation is the purpose of the stdio library function fopen. The statements that follow declare and initialize the file pointer variables infilep and outfilep:

```
FILE *infilep;
FILE *outfilep;
infilep = fopen("data.txt", "r");
outfilep = fopen("results.txt", "w");
```