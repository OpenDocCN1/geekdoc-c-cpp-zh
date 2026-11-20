per as a float. Following is the list of format specifiers that can be used with the printf() function.

| Data type | | Format specifier |
|---|---|---|
| Integer | short signed | %d or %i |
| | short unsigned | %u |
| | long singed | %ld |
| | long unsigned | %lu |
| | unsigned hexadecimal | %x |
| | unsigned octal | %o |
| Real | float | %f |
| | double | %lf |
| | long double | %Lf |
| Character | signed character | %c |
| | unsigned character | %c |
| String | | %s |

Figure 18.2

We can provide optional specifiers shown in Figure 18.3 in the format specifications.

| Specifier | Description |
|---|---|
| w | Digits specifying field width |
| . | Decimal point separating field width from precision (precision means number of places after the decimal point) |
| p | Digits specifying precision |
| - | Minus sign for left justifying the output in the specified field width |

Figure 18.3

Now a short explanation about these optional format specifiers. The field-width specifier tells printf() how many columns on screen should