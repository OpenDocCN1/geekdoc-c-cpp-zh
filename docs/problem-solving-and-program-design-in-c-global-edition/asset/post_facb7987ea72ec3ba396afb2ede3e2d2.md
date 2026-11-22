
## Syntax Display for Declarations

```
SYNTAX:   int variable_list;
          double variable_list;
          char variable_list;
```

```
EXAMPLES: int count,
          large;
          double x, y, z;
          char first_initial;
          char ans;
```

INTERPRETATION: A memory cell is allocated for each name in the variable_list. The type of data (double, int, char) to be stored in each variable specified at the beginning of the statement. One statement may extend over multiple lines. A single data type may appear in more than one variable declaration, so the following two declaration sections are equally acceptable ways of declaring the variables rate, time, and age.

```
double rate, time;      double rate;
int age;                int age;
                        double time;
```

## Data Types

data type a set of values and operations that can be performed on those values

A **data type** is a set of values and a set of operations on those values. Knowledge of the data type of an item (a variable or value) enables the C compiler to correctly specify operations on that item. A standard data type in C is a data type that is predefined, such as char, double, and int. We use the standard data types double and int as abstractions for the real numbers and integers (in the mathematical sense).

Objects of a data type can be variables or constants. A positive numeric constant (or number) in a C program can be written with or without a + sign. A numeric constant cannot contain a comma.

Numeric constants in C are considered nonnegative numbers. Although you can use a number like -10500 in a program, C views the minus sign as the negation operator (applied to the positive constant 10500) rather than as a part of the constant.

**Data Type int** In mathematics, integers are whole numbers. The int data type is used to represent integers in C. Because of the finite size of a memory cell, not all integers can be represented by type int. ANSI C specifies that the range of data type int must include at least the values -32767 through 32767. You can store an integer in a type int variable, perform the common arithmetic operations (add, subtract, multiply, and divide), and compare two integers. Some values that you can store in a type int variable are

- -10500 435 +15 -25 32767

## Data Type double

A real number has an integral part and a fractional part that are separated by a decimal point. In C, the data type double is used to represent real numbers (for example, 3.14159, 0.0005, and 150.0). You can store a real number in a type double variable, perform the common arithmetic operations (add, subtract, multiply, and divide), and compare them.

We can use scientific notation to represent real numbers (usually for very large or very small values). In normal scientific notation, the real number 1.23 × 10^5 is equivalent to 123000.0 where the exponent 5 means “move the decimal point five places to the right.” In C scientific notation, we write this number as 1.23e5 or 1.23E5. Read the letter e or E as “times 10 to the power”: 1.23e5 means 1.23 times 10 to the power 5. If the exponent has a minus sign, the decimal point is moved to the left (for example, 0.34e-4 is equivalent to 0.000034). Table 2.4 lists some real numbers and indicates which ones can be stored in a type double variable. The last line shows we can write a type double constant in C scientific notation without a decimal point.

Data type double is an abstraction for the real numbers because it does not include them all. Some real numbers are too large or too small, and some real numbers cannot be represented precisely because of the finite size of a memory cell. However, we can certainly represent enough of the real numbers in C to carry out most of the computations we wish to perform with sufficient accuracy.

## TABLE 2.4 Type double Constants (real numbers)

| Valid double Constants | Invalid double Constants |
| :--- | :--- |
| 3.14159 | 150 (no decimal point) |
| 0.005 | .12345e (missing exponent) |
| 12345.0 | 15e-0.3 (0.3 is invalid exponent) |
| 15.0e-04 (value is 0.0015) | |
| 2.345e2 (value is 234.5) | 12.5e.3 (.3 is invalid exponent) |
| 1.15e-3 (value is 0.00115) | 34,500.99 (comma is not allowed) |
| 12e+5 (value is 1200000.0) | |

![](img/e2e5ec857f54673e4aa2136a3f11f564_76_0.png)

## Differences Between Numeric Types

You may wonder why having more than one numeric type is necessary. Can the data type `double` be used for all numbers? Yes, but on many computers, operations involving integers are faster than those involving numbers of type `double`. Less storage space is needed to store type `int` values. Also, operations with integers are always precise, whereas some loss of accuracy or round-off error may occur when dealing with type `double` numbers.

These differences result from the way numbers are represented in the computer's memory. All data are represented in memory as binary strings, strings of 0s and 1s. However, the binary string stored for the type `int` value 13 is not the same as the binary string stored for the type `double` number 13.0. The actual internal representation is computer dependent, and type `double` numbers usually require more bytes of computer memory than type `int`. Compare the sample `int` and `double` formats shown in Fig. 2.2.

Positive integers are represented by standard binary numbers. If you are familiar with the binary number system, you know that the integer 13 is represented as the binary number 01101.

The format of type `double` values (also called _floating-point format_) is analogous to scientific notation. The storage area occupied by the number is divided into three sections: the sign (0 for positive numbers, 1 for negative numbers), the _mantissa_, and the _exponent_. The mantissa is a binary fraction between 0.5 and 1.0. The exponent is an integer. The mantissa and exponent are chosen so that the following formula is correct:

```
real number = mantissa × 2^exponent
```

If 64 bits are used for storage of a type `double` number, the sign would occupy 1 bit, the exponent 11 bits, and the mantissa 52 bits. Because of the finite size of a memory cell, not all real numbers in the range allowed can be represented precisely as type `double` values. We will discuss this concept later.

We have seen that type `double` values may include a fractional part, whereas type `int` values cannot. An additional advantage of the type `double` format is that a much larger range of numbers can be represented as compared to type `int`. Actual ranges vary from one implementation to another, but the ANSI standard for C specifies that the minimum range of positive values of type `int` is from 1 to 32,767 (approximately 3.3 × 10^4). The minimum range specified for positive values

| Type | Range in Typical Implementation |
| :--- | :--- |
| short | -32,767 .. 32,767 |
| unsigned short | 0 .. 65,535 |
| int | -2,147,483,647 .. 2,147,483,647 |
| unsigned | 0 .. 4,294,967,295 |
| long | -2,147,483,647 .. 2,147,483,647 |
| unsigned long | 0 .. 4,294,967,295 |

of type double is from 10^-37 to 10^37. To understand how small 10^-37 is, consider the fact that the mass of one electron is approximately 10^-27 grams, and 10^-37 is one ten-billionth of 10^-27. The enormity of 10^37 may be clearer when you realize that if you multiply the diameter of the Milky Way galaxy in kilometers by a trillion, your numeric result is just one ten-thousandth of 10^37.

ANSI C provides several integer data types in addition to int. Table 2.5 lists these types along with their ranges in a typical C implementation (short <= int <= long). Notice that the largest number represented by an unsigned integer type is about twice the magnitude of the largest value in the corresponding signed type. This results from using the sign bit as part of the number's magnitude.

Similarly, ANSI C defines three floating-point types that differ in their memory requirements: float, double, and long double. Values of type float must have at least six decimal digits of precision; both type double and long double values must have at least ten decimal digits. Table 2.6 lists the range of positive numbers representable by each of these types in a typical C implementation.

## Data Type char

Data type char represents an individual character value—a letter, a digit, or a special symbol. Each type char value is enclosed in apostrophes (single quotes) as shown here.

```
'A' 'z' '2' '9' '*' ':' '!' ' ' .
```

| Type | Approximate Range* | Significant Digits* |
| :--- | :--- | :--- |
| float | 10^-37 .. 10^38 | 6 |
| double | 10^-307 .. 10^308 | 15 |
| long double | 10^-4931 .. 10^4932 | 19 |

*In a typical C Implementation
