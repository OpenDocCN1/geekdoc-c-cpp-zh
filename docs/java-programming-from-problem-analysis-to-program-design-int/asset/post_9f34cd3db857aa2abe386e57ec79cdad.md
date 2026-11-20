
## Data Types

The objective of a Java program is to manipulate data. Different programs manipulate different data. A program designed to calculate an employee's paycheck will add, subtract, multiply, and divide numbers; some of the numbers might represent hours worked and pay rate. Similarly, a program designed to alphabetize a class list will manipulate names. You wouldn't expect a cherry pie recipe to help you bake cookies. Similarly, you wouldn't manipulate alphabetic characters with a program designed to perform arithmetic calculations. Furthermore, you wouldn't multiply or subtract names. Reflecting such underlying differences, Java categorizes data into different types, and only certain operations can be performed on a particular type of data. At first, it may seem confusing, but by being so type conscious, Java has built-in checks to guard against errors.

Data type: A set of values together with a set of operations on those values.

### Primitive Data Types

The primitive data types are the fundamental data types in Java. There are three categories of primitive data types:

- Integral, which is a data type that deals with integers, or numbers without a decimal part (and characters)
- Floating-point, which is a data type that deals with decimal numbers
- Boolean, which is a data type that deals with logical values

Integral data types are further classified into five categories: char, byte, short, int, and long.

Why are there so many categories of integral data types? Every data type has a different set of values associated with it. For example, the int data type is used to represent integers between -2147483648 (= -2^31) and 2147483647 (= 2^31 - 1). The data type short is used to represent integers between -32768 (= -2^15) and 32767 (= 2^15 - 1).

Which data type you use depends on how big a number your program needs to deal with. In the early days of programming, computers and main memory were very expensive. Only a small amount of memory was available to execute programs and manipulate data. As a result, programmers had to optimize the use of memory. Because writing a program and making it work is already a complicated process, not having to worry about the size of the memory makes for one less thing to think about. To effectively use memory, a programmer can look at the type of data used in a program and figure out which data type to use. (Memory constraints may still be a concern for programs written for applications such as a wrist watch.)

Table 2-2 gives the range of possible values associated with the five integral data types and the size of memory allocated to manipulate these values.

| Data Type | Values | Storage (in bytes) |
| :--- | :--- | :--- |
| char | 0 to 65535 (= 2^16 - 1) | 2 (16 bits) |
| byte | -128 (= -2^7) to 127 (= 2^7 - 1) | 1 (8 bits) |
| short | -32768 (= -2^15) to 32767 (= 2^15 - 1) | 2 (16 bits) |
| int | -2147483648 (= -2^31) to 2147483647 (= 2^31 - 1) | 4 (32 bits) |
| long | -9223372036854775808 (= -2^63) to 9223372036854775807 (= 2^63 - 1) | 8 (64 bits) |

The most commonly used integral data type is int. Note that the following discussion of the int data type also applies to the integral types byte, short, and long.

### int DATA TYPE

This section describes the int data type, but this discussion also applies to other integral data types. Integers in Java, as in mathematics, are numbers such as the following:

-6728, -67, 0, 78, 36782, +763

Note the following two rules from these examples:

- Positive integers do not require a + sign in front of them.
- No commas are used within an integer. Recall that in Java, commas are used for separating items in a list. Thus, 36, 782 is interpreted as two integers: 36 and 782.

### char DATA TYPE

As indicated in Table 2-2, the char data type has 65536 values, 0 to 65535. However, the main purpose of this data type is to represent single characters—that is, letters, digits, and special symbols. Therefore, the char data type can represent any key on your keyboard. When using the char data type, you enclose each character represented within single quotation marks. Examples of values belonging to the char data type include the following: 'A', 'a', '0', '*', '+', '$', '6', ' '

Note that a blank space is a character and is written as ' ', with a space between the single quotation marks.

The data type char allows only one symbol to be placed between the single quotation marks. Thus, the value 'abc' is not of type char. Furthermore, even though ! and similar special symbols are considered to be one symbol, they are not regarded as possible values of the data type char when enclosed in single quotation marks. All the individual symbols located on the keyboard that are printable are considered possible values of the char data type.

As stated in Chapter 1, each character has a specific representation in computer memory, and there are several different coding schemes for characters. Java uses the Unicode character set, which contains 65536 values numbered 0 to 65535. The position of the first character is 0, the position of the second character is 1, and so on. Other commonly used character data sets are the American Standard Code for Information Interchange (ASCII) and Extended Binary-Coded Decimal Interchange Code (EBCDIC). The ASCII character set has 128 values. ASCII is a subset of Unicode. That is, the first 128 characters of Unicode are the same as the characters in ASCII. The EBCDIC character set has 256 values and was created by IBM.

Each of the 65536 values of the Unicode character set represents a different character. For example, the value 65 represents 'A', and the value 43 represents '+'. Thus, each character has a specific non-negative integer value in the Unicode character set, which is called a collating sequence, of the character. It follows that the collating sequence of value 'A' is 65. The collating sequence is used when you compare characters. For example, the value representing 'B' is 66, so 'A' is smaller than 'B'. Similarly, '+' is smaller than 'A' because 43 is smaller than 65.

The 14th character in the Unicode (and ASCII) character set is called the newline character and is represented as '\n'. (Note that the position of the newline character in the Unicode and ASCII character sets is 13 because the position of the first character is 0). Even though the newline character is a combination of two characters, it is treated as one character. Similarly, the horizontal tab character is represented in Java as '\t', and the null character is represented as '\0' (a backslash followed by zero). (Later in this chapter, we elaborate on these special characters.) Furthermore, the first 32 characters in the Unicode and ASCII character sets are nonprintable. (See Appendix C for a list of these characters.)

### boolean DATA TYPE

The data type boolean has only two values: true and false. Also, true and false are called the logical (Boolean) values. The primary purpose of this data type is to manipulate logical (Boolean) expression. An expression that evaluates to true or false is called a logical (Boolean) expression. Logical (Boolean) expressions are formally defined and discussed in detail in Chapter 4. In Java, boolean, true, and false are reserved words. The memory allocated for the boolean data type is 1 bit.

### FLOATING-POINT DATA TYPES

To deal with decimal numbers, Java provides the floating-point data type. To facilitate our discussion of this data type, we will review a concept from a high school or college algebra course.

You may be familiar with scientific notation. For example:

```
43872918 = 4.3872918 * 10^7
.0000265 = 2.65 * 10^-5
47.9832 = 4.79832 * 10^1
```

To represent real numbers, Java uses a form of scientific notation called floating-point notation. Table 2-3 shows how Java might print a set of real numbers. In the Java floating-point notation, the letter e stands for the exponent.

TABLE 2-3 Examples of Real Numbers Printed in Java Floating-Point Notation

| Real Number | Java Floating-Point Notation |
| :--- | :--- |
| 75.924 | 7.592400e+01 |
| 0.18 | 1.800000e-01 |
| 0.0000453 | 4.530000e-05 |
| -1.482 | -1.482000e+00 |
| 7800.0 | 7.800000e+03 |

Java provides two data types to represent decimal numbers: float and double. As in the case of integral data types, the data types float and double differ in the set of values.

float: The data type float is used in Java to represent any real number between –3.4E+38 and 3.4E+38. The memory allocated for the float data type is 4 bytes.

The data type double is used in Java to represent any real number between –1.7E+308 and 1.7E+308. The memory allocated for the double data type is 8 bytes.

Other than the set of values, there is one more difference between the data types float and double. The maximum number of significant digits—that is, the number of decimal places—in float values is 6 or 7. The maximum number of significant digits in values belonging to the double type is typically 15. The maximum number of significant digits is called the precision. Sometimes float values are called single precision, and values of type double are called double precision.

> NOTE
> In Java, by default, floating-point numbers are considered to be of type double. Therefore, if you use the data type float to represent floating-point numbers in a program, you might get a warning or an error message, such as “truncation from double to float” or “possible loss of data.” To avoid such messages, you should use the double data type. For illustration purposes and to avoid such messages in programming examples, this book mostly uses the data type double to represent floating-point numbers. However, if you need to explicitly use a float value in a program, specify that the decimal value is a float value using the letter f at the end of the number. For example, 28.75f represents a float value while 28.75 represents a double value.
