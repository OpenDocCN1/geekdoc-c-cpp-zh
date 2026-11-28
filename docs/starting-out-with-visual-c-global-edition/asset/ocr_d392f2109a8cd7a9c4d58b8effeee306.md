# Specifying the Precision

Each numeric format string can optionally be followed by an integer that indicates how many digits to display after the decimal point. For example, the format "n3" displays three digits after the decimal point. Table 3-10 shows a variety of numeric formatting examples, based on the North American locale.

| Number | Format String | ToString( ) Return Value |
| :--- | :--- | :--- |
| 12.3 | "n3" | 12.300 |
| 12.348 | "n2" | 12.35 |
| 1234567.1 | "N" | 1,234,567.10 |
| 123456.0 | "f2" | 123456.00 |
| 123456.0 | "e3" | 1.235e+005 |
| .234 | "p" | 23.40 % |
| -1234567.8 | "C" | ($1,234,567.80) |

# Rounding

Rounding can occur when the number of digits you have specified after the decimal point in the format string is smaller than the precision of the numeric value. Suppose, for example, that the value 1.235 were displayed with a format string of "n2". Then the displayed value would be 1.24. If the next digit after the last displayed digit is 5 or higher, the last displayed digit is rounded away from zero. Table 3-11 shows examples of rounding using a format string of "n2".

| Number | Formatted As |
| :--- | :--- |
| 1.234 | 1.23 |
| 1.235 | 1.24 |
| 1.238 | 1.24 |
| -1.234 | -1.23 |
| -1.235 | -1.24 |
| -1.238 | -1.24 |

# Using Leading Zeros with Integer Values

You can use the "d" or "D" formatting strings with integers to specify the minimum width for displaying the number. Leading zeros are inserted if necessary. Table 3-12 shows examples.

| Integer Value | Format String | Formatted As |
| :--- | :--- | :--- |
| 23 | "d" | 23 |
| 23 | "d4" | 0023 |
| 1 | "d2" | 01 |