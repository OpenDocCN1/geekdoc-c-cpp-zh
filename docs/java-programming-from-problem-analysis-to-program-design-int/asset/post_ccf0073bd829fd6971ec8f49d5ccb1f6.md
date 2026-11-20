
In this expression, we want to determine whether the substring in str2 starting at position 17 and of length 4 is the same as the substring in str4 starting at position 9 and of length 4. This expression returns true because these substrings are the same.

The program Ch3_SomeStringMethods.java, which shows the effect of the preceding statements, can be found in the Additional Student Files folder at www.cengagebrain.com.

To summarize the preceding discussion of the class String:

- 1. String variables are reference variables.
- 2. A string object is an instance of the class String.
- 3. The class String contains various methods to process strings.
- 4. A String variable invokes a String method using the dot operator, the method name, and the set of arguments (if any) required by the method.

## Input/Output

A program performs three basic operations; it gets data into the program, it manipulates the data, and it outputs the results. In Chapter 2, you learned how to manipulate numeric data using arithmetic operations. Because writing programs for input/output (I/O) is quite complex, Java offers extensive support for I/O operations by providing a substantial number of I/O classes, such as the class Scanner. In the remainder of this chapter, you will:

- Learn how to format output using the method printf.
- Learn other ways to input data and output results in Java.
- Learn how to format the output of decimal numbers to a specific number of decimal places.
- Learn how to instruct the program to read data from, or write output to, a file. If there is a large amount of data, inputting data from the keyboard every time you execute your program is not practical. Similarly, if the output is large or you want to save the output for later use, you must save a program's output to a file.

## Formatting Output with printf

In Chapter 2, you learned how to show the output of a program on the standard output device using the standard output object System.out and the methods print and println. More specifically, to output the results, you used statements such as System.out.print(expression) and/or System.out.println(expression), where expression is evaluated and its value is output. However, the methods print and println cannot directly format certain outputs in a specific manner. For example, the default output of floating-point numbers is typically up to 6 decimal places for float values and up to 15 decimal places for `double` values. Moreover, sometimes we would like to align the output in certain columns. To format the output in a specific manner, you can use the method `printf`.

A syntax to use the method `printf` to produce the output on the standard output device is:

```
System.out.printf(formatString);
```

or:

```
System.out.printf(formatString, argumentList);
```

where `formatString` is a string specifying the format of the output and `argumentList` is a list of arguments. The `argumentList` is a list of arguments that consists of constant values, variables, or expressions. If `argumentList` has more than one argument, then the arguments are separated with commas.

For example, the statement:

```
System.out.printf("Hello there!");       //Line 1
```

consists of only the format string, and the statement:

```
System.out.printf("there are %.2f inches in %d centimeters.\n", centimeters / 2.54, centimeters); //Line 2
```

consists of both the format string and `argumentList`, where `centimeters` is a variable of type `int`. Notice that the argument list consists of the expression `centimeters / 2.54` and the variable `centimeters`. Also notice that the format string consists of the two specifiers, `%.2f` and `%d`; these are called **format specifiers**. By default, format specifiers and the arguments in `argumentList` have a one-to-one correspondence. Here, the first format specifier, `%.2f` is matched with the first argument, which is the expression `centimeters / 2.54`. It says to output the value of the expression `centimeters / 2.54` to two decimal places. The second format specifier `%d` is matched with the second argument, which is `centimeters`. It says to output the value of `centimeters` as a (decimal) integer. (The format specifier `\n` positions the insertion point at the beginning of the next line.)

The output of the statement in Line 1 is:

Hello there!

Suppose that the value of `centimeters` is 150. Now (to 14 decimal places):

centimeters / 2.54 = 150 / 2.54 = 59.05511811023622

Therefore, the output of the statement in Line 2 is:

There are 59.06 inches in 150 centimeters.

Notice that the value of the expression `centimeters / 2.54` is rounded and printed to two decimal places.

It follows that when outputting the format string, the format specifiers are replaced with the formatted values of the corresponding arguments.

A format specifier for general, character, and numeric types has the following syntax:

```
%[argument_index$][flags][width][.precision]conversion
```

The expressions in square brackets are optional. That is, they may or may not appear in a format specifier.

The option argument_index is a (decimal) integer indicating the position of the argument in the argument list. The first argument is referenced by "1$", the second by "2$", and so on.

The option flags is a set of characters that modifies the output format. The set of valid flags depends on the conversion.

The option width is a (decimal) integer indicating the minimum number of characters to be written to the output.

The option precision is a (decimal) integer usually used to restrict the number of characters. The specific behavior depends on the conversion.

The required conversion is a character indicating how the argument should be formatted. The set of valid conversions for a given argument depends on the argument's data type. Table 3-2 summarizes some of the supported conversions.

### TABLE 3-2 Some of Java's Supported Conversions

| 's' | general | The result is a string |
| --- | --- | --- |
| 'c' | character | The result is a Unicode character |
| 'd' | integral | The result is formatted as a (decimal) integer |
| 'e' | floating point | The result is formatted as a decimal number in computerized scientific notation |
| 'f' | floating point | The result is formatted as a decimal number |
| '%' | percent | The result is '%' |
| 'n' | line separator | The result is the platform-specific line separator |

The method printf is available in Java 5.0 and higher versions.

The following example shows how the conversions f and e work to output floating-point numbers in fixed decimal and scientific formats.

## EXAMPLE 3-4

```
//Example: Fixed and scientific format
public class ScientificVsFixed
{
    public static void main(String[] args)
    {
        double hours = 35.45;
        double rate = 15.00;
        double tolerance = 0.01000;

        System.out.println("Fixed decimal notation:");
        System.out.printf("hours = %.2f, rate = %.2f, pay = %.2f,"
                + " tolerance = %.2f%n%n",
                hours, rate, hours * rate, tolerance);

        System.out.println("Scientific notation:");
        System.out.printf("hours = %e, rate = %e, pay = %e,%n"
                + "tolerance = %e%n",
                hours, rate, hours * rate, tolerance);
    }
}
```

### Sample Run:

Fixed decimal notation:
hours = 35.45, rate = 15.00, pay = 531.75, tolerance = 0.01

Scientific notation:
hours = 3.545000e+01, rate = 1.500000e+01, pay = 5.317500e+02,
tolerance = 1.000000e-02

The sample run shows how the value of hours, rate, pay, and tolerance are printed in fixed decimal format and in scientific notation. First the values are printed in fixed decimal format using the conversion f and then the values are printed in scientific notation using the conversion e.

## EXAMPLE 3-5

```
//Program to illustrate how to format the outputting of
//decimal numbers.

public class FormattingDecimalNumNew
{                         //Line 1
    static final double PI = 3.14159265;   //Line 2
                                                //Line 3

    public static void main(String[] args)  //Line 4
    {                                       //Line 5
        double radius = 12.67;              //Line 6
        double height = 12.00;              //Line 7
