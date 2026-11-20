
![](img/a7a3ea72276c112c1453bb006c12f3e8_92_0.png)

Java makes an important distinction between primitive types and reference types.

- Primitive types are the data types defined by the language itself.
- Reference types are types defined by classes in the Java application programming interface (API) or by classes you create rather than by the language itself.

A key difference between a primitive type and a reference type is that the memory location associated with a primitive-type variable contains the actual value of the variable. As a result, primitive types are sometimes called value types. By contrast, the memory location associated with a reference-type variable contains an address (called a pointer) that indicates the memory location of the actual object. I explain reference types more fully in the section “Using Reference Types,” later in this chapter, so don’t worry if this explanation doesn’t make sense just yet.

![](img/a7a3ea72276c112c1453bb006c12f3e8_92_1.png)

It isn’t quite true that reference types are defined by the Java API and not by the Java language specification. A few reference types, such as Object and String, are defined by classes in the API, but those classes are specified in the Java Language API. Also, a special type of variable called an array, which can hold multiple occurrences of primitive- or reference-type variables, is considered to be a reference type.

Java defines a total of eight primitive types, listed in Table 2-1. Of the eight primitive types, six are for numbers, one is for characters, and one is for true/false values.

| Type | Explanation |
| :--- | :--- |
| int | A 32-bit (4-byte) integer value |
| short | A 16-bit (2-byte) integer value |
| long | A 64-bit (8-byte) integer value |
| byte | An 8-bit (1-byte) integer value |
| float | A 32-bit (4-byte) floating-point value |
| double | A 64-bit (8-byte) floating-point value |
| char | A 16-bit character using the Unicode encoding scheme |
| boolean | A true or false value |

## Integer types

An integer is a whole number — that is, a number with no fractional or decimal portion. Java has four integer types, which you can use to store numbers of varying sizes. The most commonly used integer type is int. This type uses 4 bytes to store an integer value that can range from about negative 2 billion to positive 2 billion.

If you're writing the application that counts how many hamburgers McDonald's has sold, an int variable may not be big enough. In that case, you can use a long instead. long is a 64-bit integer that can hold numbers ranging from about negative 9,000 trillion to positive 9,000 trillion. (That's a big number, even by federal deficit standards.)

In some cases, you may not need integers as large as the standard int type provides. For those cases, Java provides two smaller integer types. The short type represents a two-digit integer, which can hold numbers from -32,768 to +32,767, and the byte type defines an 8-bit integer that can range from -128 to +127.

Although the short and byte types require less memory than the int and long types, there's usually little reason to use them for desktop applications, where memory is usually plentiful. A few bytes here or there won't make any difference in the performance of most programs — so you should stick to int and long most of the time. Also, use long only when you know that you're dealing with numbers too large for int.

In Java, the size of integer data types is specified by the language and is the same regardless of what computer a program runs on. This is a huge improvement over the C and C++ languages, which let compilers for different platforms determine the optimum size for integer data types. As a result, a C or C++ program written and tested on one type of computer may not execute identically on another computer.

Java allows you to promote an integer type to a larger integer type. Java allows the following:

```
int xInt;
long yLong;
xInt = 32;
yLong = xInt;
```

Here you can assign the value of the xInt variable to the yLong variable because yLong is larger than xInt. Java does not allow the converse, however.

```
int xInt;
long yLong;
yLong = 32;
xInt = yLong;
```

The value of the yLong variable cannot be assigned to the xInt because xInt is smaller than yLong. Because this assignment may result in a loss of data, Java doesn't allow it. (If you need to assign a long to an int variable, you must use explicit casting, as described in the "Type casting" section, later in this chapter.)

A feature that was new in Java 7 allows you to include underscores to make longer numbers easier to read. Thus, the following statements both assign the same value to the variables xLong1 and xLong2:

```
long xLong1 = 58473882;
long xLong2 = 58_473_882;
```

## Floating-point types

Floating-point numbers are numbers that have fractional parts (usually expressed with a decimal point). You should use a floating-point type whenever you need a number with a decimal, such as 19.95 or 3.1415.

Java has two primitive types for floating-point numbers: float, which uses 4 bytes, and double, which uses 8 bytes. In almost all cases, you should use the double type whenever you need numbers with fractional values.

The precision of a floating-point value indicates how many significant digits the value can have following its decimal point. The precision of a float type is only about six or seven decimal digits, which isn't sufficient for most types of calculations. If you use Java to write a payroll system, for example, you might get away with using float variables to store salaries for employees such as teachers or firefighters, but not for professional baseball players or corporate executives.

By contrast, double variables have a precision of about 15 digits, which is enough for most purposes.

Floating-point numbers actually use exponential notation (also called scientific notation) to store their values. That means that a floating-point number actually records two numbers: a base value (also called the mantissa) and an exponent. The actual value of the floating-point number is calculated by multiplying the mantissa by 2 raised to the power indicated by the exponent. For float types, the exponent can range from -127 to +128. For double types, the exponent can range from -1,023 to +1,024. Thus both float and double variables are capable of representing very large and very small numbers.

You can find more information about some of the nuances of working with floating-point values in Book II, Chapter 3.

When you use a floating-point literal, you should always include a decimal point, like this:

```
double period = 99.0;
```

If you omit the decimal point, the Java compiler treats the literal as an integer. Then, when it sees that you’re trying to assign the integer literal to a double variable, the compiler converts the integer to a double value. This avoidable conversion step uses some precious processing time.

To save that time, you can add an F or D suffix to a floating-point literal to indicate whether the literal itself is of type float or double. For example:

```
float value1 = 199.33F;
double value2 = 200495.995D;
```

### Getting scientific with floats and doubles

If you have a scientific mind, you may want to use scientific notation when you write floating-point literals. The equation

Note that the exponent can be negative to indicate values smaller than 1. The equation

```
double e = 5.10e+6;
double impulse = 23e-7;
```

is equivalent to

```
double e = 5100000D;
double impulse = 0.0000023;
```

The sign is optional if the exponent is positive, so you can also write

```
double e = 5.10e6;
```

If you omit the suffix, D is assumed. As a result, you can usually omit the D suffix for double literals.

Interestingly, floating-point numbers have two distinct zero values: a negative zero and a positive zero. You don't have to worry about these much, because Java treats them as equal. Still, they would make for a good question on Jeopardy! (“I’ll take Weird Numbers for $200, Alex.”)

![](img/a7a3ea72276c112c1453bb006c12f3e8_96_0.png)

## The char type

The char type represents a single character from the Unicode character set. It’s important to keep in mind that a character is not the same as a string; you find out about strings later in this chapter, in the section “Working with Strings.” For now, just realize that a char variable can store just one character, not a sequence of characters, as a string can.

To assign a value to a char variable, you use a character literal, which is always enclosed in apostrophes rather than quotes. Here’s an example:

```
char code = 'X';
```

Here the character X is assigned to the variable named code.

The following statement won’t compile:

```
char code = "X"; // error -- should use apostrophes, not quotes
```

That’s because quotation marks are used to mark strings, not character constants.

Unicode is a 2-byte character code that can represent the characters used in most languages throughout the world. Currently, about 35,000 codes in the Unicode character set are defined, which leaves another 29,000 codes unused. The first 256 characters in the Unicode character set are the same as the characters of the ASCII character set, which is the most commonly used character set for computers with Western languages.

![](img/a7a3ea72276c112c1453bb006c12f3e8_96_1.png)

For more information about the Unicode character set, see the official Unicode website at www.unicode.org.

Character literals can also use special escape sequences to represent special characters. Table 2-2 lists the available escape sequences. These escape sequences let you create literals for characters that can’t otherwise be typed within a character constant.
