
![](img/7bdfb16b216e105fe58410de9f72b932_1450_0.png)

Fig. G.24 | Formatting output with class Formatter. (Part 2 of 2)

Line 12 invokes method format to format the output. Like printf, method format takes a format string and an argument list. The difference is that printf sends the formatted output directly to the standard output stream, while format sends the formatted output to the destination specified by its constructor (a string in memory in this program). Line 15 invokes the Formatter's toString method to get the formatted data as a string, which is then displayed in a message dialog.

Class String also provides a static convenience method named format that enables you to create a string in memory without the need to first create a Formatter object. Lines 11–12 and line 15 in Fig. G.24 could have been replaced by

```
String s = String.format( "%d = %#o = %#x", 10, 10, 10 );
JOptionPane.showMessageDialog( null, s );
```

## G.14 Wrap-Up

This appendix summarized how to display formatted output with various format characters and flags. We displayed decimal numbers using format characters d, o, x and X; floating-point numbers using format characters e, E, f and g; and dates and times in various format using format characters t and T and their conversion suffix characters. You learned how to display output with field widths and precisions. We introduced the flags +, -, space, #, 0 and , (that are used together with the format characters to produce output. We also demonstrated how to format output with class Formatter.

## Summary

### Section G.2 Streams

- Input and output are usually performed with streams, which are sequences of bytes.
- Normally, the standard input stream is connected to the keyboard, and the standard output stream is connected to the computer screen.

### Section G.3 Formatting Output with printf

- The printf format string describes the formats in which the output values appear. The format specifier consists of argument indices, flags, field widths, precisions and conversion characters.

### Section G.4 Formatting Integers

- Integers are printed with the conversion characters d for decimal integers, o for integers in octal form and x (or X) for integers in hexadecimal form. X displays uppercase letters.

### Section G.5 Printing Floating-Point Numbers

- Floating-point values are printed with the conversion characters e (or E) for exponential notation, f for regular floating-point notation, and g (or G) for either e (or E) notation or f notation. For the g conversion specifier, the e conversion character is used if the value is less than 10^-3 or greater than or equal to 10^6; otherwise, the f conversion character is used.

### Section G.6 Printing Strings and Characters

- The conversion character c prints a character.
- The conversion character s (or S) prints a string of characters. Conversion character S displays the output in uppercase letters.

### Section G.7 Printing Dates and Times

- The conversion character t (or T) followed by a conversion suffix character prints the date and time in various forms. Conversion character T displays the output in uppercase letters.
- Conversion character t (or T) requires the argument to be of type long, Long, Calendar or Date.

### Section G.8 Other Conversion Characters

- Conversion character b (or B) outputs the string representation of a boolean or Boolean. These conversion characters also output "true" for non-null references and "false" for null references. Conversion character B outputs uppercase letters.
- Conversion character h (or H) returns null for a null reference and a String representation of the hash-code value (in base 16) of an object. Hash codes are used to store and retrieve objects in Hashtables and HashMaps. Conversion character H outputs uppercase letters.
- The conversion character n prints the platform-specific line separator.
- The conversion character % is used to display a literal %.

### Section G.9 Printing with Field Widths and Precisions

- If the field width is larger than the object being printed, the object is right justified in the field.
- Field widths can be used with all conversion characters except the line-separator conversion.
- Precision used with floating-point conversion characters e and f indicates the number of digits that appear after the decimal point. Precision used with floating-point conversion character g indicates the number of significant digits to appear.
- Precision used with conversion character s indicates the number of characters to be printed.
- The field width and the precision can be combined by placing the field width, followed by a decimal point, followed by the precision between the percent sign and the conversion character.

### Section G.10 Using Flags in the printf Format String

- The - flag left justifies its argument in a field.
- The + flag prints a plus sign for positive values and a minus sign for negative values.
- The space flag prints a space preceding a positive value. The space flag and the + flag cannot be used together in an integer conversion character.
- The # flag prefixes 0 to octal values and 0x to hexadecimal values.
- The 0 flag prints leading zeros for a value that does not occupy its entire field.
- The comma (,) flag uses the locale-specific thousands separator to display integer and floating-point numbers.
- The ( flag encloses a negative number in parentheses.

### Section G.11 Printing with Argument Indices

- An argument index is an optional decimal integer followed by a $ sign that indicates the position of the argument in the argument list.

- Argument indices enable programmers to reorder the output so that the arguments in the argument list are not necessarily in the order of their corresponding format specifiers. Argument indices also help avoid duplicating arguments.

### Section G.13 Formatting Output with Class Formatter

- Class Formatter (in package java.util) provides the same formatting capabilities as printf. Formatter is a utility class that enables programmers to print formatted output to various destinations, including GUI components, files and other output streams.

- Formatter method format outputs formatted data to the destination specified by the Formatter constructor.

- String static method format formats data and returns the formatted data as a String.

## Self-Review Exercises

### G.1 Fill in the blanks in each of the following:

- a) All input and output is dealt with in the form of ______.
- b) The ______ stream is normally connected to the keyboard.
- c) The ______ stream is normally connected to the computer screen.
- d) System.out's ______ method can be used to format text that is displayed on the standard output.
- e) The conversion character ______ may be used to output a decimal integer.
- f) The conversion characters ______ and ______ are used to display integers in octal and hexadecimal form, respectively.
- g) The conversion character ______ is used to display a floating-point value in exponential notation.
- h) The conversion characters e and f are displayed with ______ digits of precision to the right of the decimal point if no precision is specified.
- i) The conversion characters ______ and ______ are used to print strings and characters, respectively.
- j) The conversion character ______ and conversion suffix character ______ are used to print time for the 24-hour clock as hour:minute:second.
- k) The ______ flag causes output to be left justified in a field.
- l) The ______ flag causes values to be displayed with either a plus sign or a minus sign.
- m) The argument index ______ corresponds to the second argument in the argument list.
- n) Class ______ has the same capability as printf, but allows programmers to print formatted output to various destinations besides the standard output stream.

### G.2 Find the error in each of the following and explain how it can be corrected.

- a) The following statement should print the character 'c'. System.out.printf( "%c", 'c' );
- b) The following statement should print 9.375%. System.out.printf( "%f%3%", 9.375 );
- c) The following statement should print the argument in the argument list. System.out.printf( "%2$s\n", "Mon", "Tue", "Wed", "Thu", "Fri" );
- d) System.out.printf( "A string in quotes\"" );
- e) System.out.printf( "%d, %d, 12, 20 );
- f) System.out.printf( "%s\n", 'Richard' );
