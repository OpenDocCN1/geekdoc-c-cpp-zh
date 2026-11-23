
With .NET, a short is no longer quite so short; it is 16 bits long. The int type is 32 bits long. The long type reserves 64 bits for values. All integer-type variables can be assigned values in decimal, hex, or binary notation. Binary notation requires the 0b prefix; hex notation requires the 0x prefix.

```
long x = 0x12ab;
```

Binary notation is discussed later in the section “Working with Binary Values.”

If there is any ambiguity about whether an integer is int, uint, long, or ulong, it defaults to an int. To specify which of the other integer types the value should take, you can append one of the following characters to the number:

- uint ui = 1234U;
- long l = 1234L;
- ulong ul = 1234UL;

You can also use lowercase u and l, although the latter could be confused with the integer 1 (one).

## Digit Separators

C# 7 offers digit separators. These separators help with readability and don’t add any functionality. For example, you can add underscores to numbers, as shown in the following code snippet (code file UsingNumbers/Program.cs):

```
long l1 = 0x121_4567_89ab_cedf;
```

The underscores used as separators are ignored by the compiler. With the preceding sample, reading from the right every 16 bits (or four hexadecimal characters) a digit separator is added. The result is a lot more readable than the alternative:

```
long l2 = 0x123456789abcdef;
```

Because the compiler just ignores the underscores, you are responsible for ensuring readability. You can put the underscores at any position, you need to make sure it helps readability, not as shown in this example:

```
long l3 = 0x12345_6789_abc_ed_f;
```

It’s useful to have it allowed on any position as this allows for different use cases—for example, to work with hexadecimal or octal values, or to separate different bits needed for a protocol (as shown in the next section).

> NOTE Digit separators are new with C# 7. C# 7.0 doesn’t allow leading digit separators, having the separator before the value (and after the prefix). Leading digit separators can be used with C# 7.2.

## Working with Binary Values

Besides offering digit separators, C# 7 also makes it easier to assign binary values to integer types. If you prefix the variable value with the 0b literal, it’s only allowed to use 0 and 1. Only binary values are allowed to assign to the variable, as you can see in the following code snippet (code file UsingNumbers/Program.cs):

```
uint binary1 = 0b1111_1110_1010_1100_1001_1010_1010_1000;
```

This preceding code snippet uses an unsigned int with 32 bits available. Digit separators help a lot with readability in binary values. This snippet makes a separation every four bits. Remember, you can write this in the hex notation as well:

```
uint hex1 = 0xfedcba98;
```

Using the separator every three bits helps when you're working with the octal notation, where characters are used between 0 (000 binary) and 7 (111 binary).

```
uint binary2 = 0b111_110_101_100_011_010_001_000;
```

The following example shows how to define values that could be used in a binary protocol where two bits define the rightmost part, six bits are in the next section, and the last two sections have four bits to complete 16 bits:

```
ushort binary3 = 0b1111_0000_1010_1011;
```

Remember to use the correct integer type for the number of bits needed: ushort for 16, uint for 32, and ulong for 64 bits.

> NOTE Read Chapter 6, “Operators and Casts,” and Chapter 11, “Special Collections,” for additional information on working with binary data.

> NOTE Binary literals are new with C# 7.

## Floating-Point Types

Although C# provides a plethora of integer data types, it supports floating-point types as well.

| NAME | .NET TYPE | DESCRIPTION | SIGNIFICANT FIGURES | RANGE (APPROXIMATE) |
|---|---|---|---|---|
| float | System.Single | 32-bit, single-precision floating point | 7 | ±1.5 x 10^-24 to ±3.4 x 10^38 |
| double | System.Double | 64-bit, double-precision floating point | 15/16 | ±5.0 x 10^-324 to ±1.7 x 10^308 |

The float data type is for smaller floating-point values, for which less precision is required. The double data type is bulkier than the float data type but offers twice the precision (15 digits).

If you hard-code a non-integer number (such as 12.3), the compiler will normally assume that you want the number interpreted as a double. To specify that the value is a float, append the character F (or f) to it:

```
float f = 12.3f;
```

## The Decimal Type

The decimal type represents higher-precision floating-point numbers, as shown in the following table.

| NAME | .NET TYPE | DESCRIPTION | SIGNIFICANT FIGURES | RANGE (APPROXIMATE) |
|---|---|---|---|---|
| decimal | System.Decimal | 128-bit, high-precision decimal notation | 28 | ±1.0 x 10^-28 to ±7.9 x 10^28 |

One of the great things about the .NET and C# data types is the provision of a dedicated decimal type for financial calculations. How you use the 28 digits that the decimal type provides is up to you. In other words, you can track smaller dollar amounts with greater accuracy for cents or larger dollar amounts with more rounding in the fractional portion. Bear in mind, however, that decimal is not implemented under the hood as a primitive type, so using decimal has a performance effect on your calculations.

To specify that your number is a decimal type rather than a double, a float, or an integer, you can append the M (or m) character to the value, as shown here:

```
decimal d = 12.30M;
```

## The Boolean Type

The C# bool type is used to contain Boolean values of either true or false.

| NAME | .NET TYPE | DESCRIPTION | SIGNIFICANT FIGURES | RANGE |
|---|---|---|---|---|
| bool | System.Boolean | Represents true or false | NA | true or false |

You cannot implicitly convert bool values to and from integer values. If a variable (or a function return type) is declared as a bool, you can only use values of true and false. You get an error if you try to use zero for false and a nonzero value for true.

## The Character Type

For storing the value of a single character, C# supports the char data type.

| NAME | .NET TYPE | VALUES |
|---|---|---|
| char | System.Char | Represents a single 16-bit (Unicode) character |

Literals of type char are signified by being enclosed in single quotation marks—for example, 'A'. If you try to enclose a character in double quotation marks, the compiler treats the character as a string and throws an error.

As well as representing chars as character literals, you can represent them with four-digit hex Unicode values (for example, '\u0041'), as integer values with a cast (for example, (char)65), or as hexadecimal values (for example, '\x0041'). You can also represent them with an escape sequence, as shown in the following table.

| ESCAPE SEQUENCE | CHARACTER |
|---|---|
| \' | Single quotation mark |
| \" | Double quotation mark |
| \\ | Backslash |
| \0 | Null |
| \a | Alert |
| \b | Backspace |
| \f | Form feed |
| \n | Newline |
| \r | Carriage return |
| \t | Tab character |
| \v | Vertical tab |

## Literals for Numbers

The following table summarizes the literals that can be used for numbers. The table repeats the literals from the preceding sections so they're all collected in one place.

| LITERAL | POSITION | DESCRIPTION |
|---|---|---|
| U | Postfix | unsigned int |
| L | Postfix | long |
| UL | Postfix | unsigned long |
| F | Postfix | float |
| M | Postfix | decimal (money) |
| 0x | Prefix | Hexadecimal number; values from 0 to F are allowed |
| 0b | Prefix | Binary number; only 0 and 1 are allowed |
| true | NA | Boolean value |
| false | NA | Boolean value |

## Predefined Reference Types

C# supports two predefined reference types, object and string, described in the following table.

| NAME | .NET TYPE | DESCRIPTION |
|---|---|---|
| object | System.Object | The root type. All other types (including value types) are derived from object. |
| string | System.String | Unicode character string |

## The object Type

Many programming languages and class hierarchies provide a root type, from which all other objects in the hierarchy are derived. C# and .NET are no exception. In C#, the object type is the ultimate parent type from which all other intrinsic and user-defined types are derived. This means that you can use the object type for two purposes:

- You can use an object reference to bind to an object of any particular subtype. For example, in Chapter 6, “Operators and Casts,” you see how you can use the object type to box a value object on the stack to move it to the heap; object references are also useful in reflection, when code must manipulate objects whose specific types are unknown.

- The object type implements a number of basic, general-purpose methods, which include Equals, GetHashCode, GetType, and ToString. Responsible user-defined classes might need to provide replacement implementations of some of these methods using an object-oriented technique known as overriding, which is discussed in Chapter 4, “Object-Oriented Programming with C#.” When you override one of these methods, you supply your own implementation that is appropriate for representing a string representation of itself. If you don’t provide your own implementations for these methods in your classes, the compiler picks up the implementations in object, which might or might not be correct or sensible in the context of your classes.

You examine the object type in more detail in subsequent chapters.
