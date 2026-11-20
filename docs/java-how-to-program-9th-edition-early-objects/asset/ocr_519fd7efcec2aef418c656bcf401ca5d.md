```
1
12
123
1234
12345
-1
-12
-123
-1234
-12345
```

# Fig. G.12 | Right justifying integers in fields. (Part 2 of 2.)

# Common Programming Error G.3

> Not providing a sufficiently large field width to handle a value to be printed can offset other data being printed and produce confusing outputs. Know your data!

Method printf also provides the ability to specify the precision with which data is printed. Precision has different meanings for different types. When used with floating-point conversion characters e and f, the precision is the number of digits that appear after the decimal point. When used with conversion characters g, a or A, the precision is the maximum number of significant digits to be printed. When used with conversion character s, the precision is the maximum number of characters to be written from the string. To use precision, place between the percent sign and the conversion specifier a decimal point (.) followed by an integer representing the precision. Figure G.13 demonstrates the use of precision in format strings. When a floating-point value is printed with a precision smaller than the original number of decimal places in the value, the value is rounded. Also, the format specifier %.3g indicates that the total number of digits used to display the floating-point value is 3. Because the value has three digits to the left of the decimal point, the value is rounded to the ones position.

The field width and the precision can be combined by placing the field width, followed by a decimal point, followed by a precision between the percent sign and the conversion character, as in the statement

```
printf( "%9.3f", 123.456789 );
```

which displays 123.457 with three digits to the right of the decimal point right justified in a nine-digit field—this number will be preceded in its field by two blanks.

```
1 // Fig. G.13: PrecisionTest.java
2 // Using precision for floating-point numbers and strings.
3
4 public class PrecisionTest
5 {
6    public static void main( String[] args )
7    {
8       double f = 123.94536;
9       String s = "Happy Birthday";
```

# Fig. G.13 | Using precision for floating-point numbers and strings. (Part 1 of 2.)