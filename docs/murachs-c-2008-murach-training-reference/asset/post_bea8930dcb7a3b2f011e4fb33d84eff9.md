
## How to work with numeric and string data

To start your mastery of the C++ language, this chapter shows you how to work with the various types of data that C++ offers. In particular, you'll learn how to perform arithmetic operations on numeric data, how to work with string data, and how to convert one type of data to another.

- **How to work with the built-in value types** .................... 90
- The built-in value types .................................... 90
- How to declare and initialize variables ..................... 92
- How to declare and initialize constants ..................... 92
- How to code arithmetic expressions .......................... 94
- How to code assignment statements ........................... 96
- How to work with the order of precedence .................... 98
- How to work with casting .................................... 100
- How to use the Math class ................................... 102
- **How to work with strings** .................................... 104
- Basic skills for working with strings ....................... 104
- How to work with escape sequences ........................... 106
- **How to convert data types** ................................... 108
- The .NET structures and classes that define data types ...... 108
- How to use methods to convert data types .................... 110
- How to convert numbers to formatted strings ................. 112
- **Two other skills for working with data** ...................... 114
- How to work with scope ...................................... 114
- How to declare and use enumerations ......................... 116
- **Two versions of the Invoice Total application** ............... 118
- The basic Invoice Total application ......................... 118
- The enhanced Invoice Total application ...................... 120
- **Perspective** ................................................. 122

## How to work with the built-in value types

To start, this chapter shows you how to work with the built-in data types that the .NET Framework provides. As you will see, these consist of value types and reference types. You’ll learn about the value types first.

### The built-in value types

Figure 4-1 summarizes the value types that the .NET Framework provides. To refer to each of these data types, C++ provides a keyword. You can use the first thirteen data types to store numbers, and you can use the last two data types to store characters and true or false values.

The first ten data types are used to store integers, which are numbers that don’t contain decimal places (whole numbers). When you use one of the integer types, you should select an appropriate size. Most of the time, you can use the int (or equivalent long) type. However, you may need to use the long long type if the value is too large for the int type. On the other hand, if you’re working with smaller numbers and you need to save system resources, you can use the short or char type. If you’re working with positive numbers, you can use the unsigned versions of these types to double your positive range.

You can use the float and double (or equivalent long double) data types to store numbers that contain decimal places. As you can see, the double data type is more precise than the float data type because it provides for more significant digits. Because of that, you’re likely to use double whenever you perform decimal calculations.

You can use the wchar_t type to store a single “wide” character. Since C++ supports the two-byte Unicode character set, it can store practically any character from any language around the world. As a result, you can use C++ to create programs that read and print Greek or Chinese characters. In practice, though, you’ll usually work with the characters that are stored in the older one-byte ASCII character set. These characters correspond with the first 256 characters of the Unicode character set. You can also work with ASCII characters using the char data type.

Last, you can use the bool type to store a true value or false value. This type of value is known as a Boolean value.

### The built-in value types

| C++ keyword | Bytes | .NET type | Description |
| :--- | :--- | :--- | :--- |
| char | 1 | SByte | A signed integer value from -128 to 127 |
| unsigned char | 1 | Byte | A positive integer value from 0 to 255 |
| short | 2 | Int16 | An integer from -32,768 to +32,767 |
| unsigned short | 2 | UInt16 | An unsigned integer from 0 to 65,535 |
| int | 4 | Int32 | An integer from -2,147,483,648 to +2,147,483,647 |
| unsigned int | 4 | UInt32 | An unsigned integer from 0 to 4,294,967,295 |
| long | 4 | Int32 | Same as int |
| unsigned long | 4 | UInt32 | Same as unsigned int |
| long long | 8 | Int64 | An integer from -9,223,372,036,854,775,808 to +9,223,372,036,854,775,807 |
| unsigned long long | 8 | UInt64 | An unsigned integer from 0 to +18,446,744,073,709,551,615 |
| float | 4 | Single | ±3.4×10 with approximately 7 significant digits |
| double | 8 | Double | ±1.7×10 with approximately 15 significant digits |
| long double | 8 | Double | Same as double. |
| wchar_t | 2 | Char | A single Unicode character |
| bool | 1 | Boolean | A true or false value |

### Description

- The built-in data types are actually aliases for the data types defined by the Common Type System of the .NET Framework.
- All of the data types shown in this figure are value types, which mean that they store their own data. In contrast, reference types store a reference to the area of memory where the data is stored. See figure 4-10 for more information on value types and reference types.
- A bit is a binary digit that can have a value of one or zero. A byte is a group of eight bits. As a result, the number of bits for each data type is the number of bytes multiplied by 8.
- Integers are whole numbers, and the first ten types above provide for signed and unsigned integers of various sizes.
- The Unicode character set provides for over 65,000 characters, with two bytes used for each character. Each character maps to an integer value.
- The older ASCII character set that's used by most operating systems provides for 256 characters with one byte used for each character. In the Unicode character set, the first 256 characters correspond to the 256 ASCII characters.
- A bool data type stores a Boolean value that's either true or false.

## How to declare and initialize variables

A variable stores a value that can change as the program executes. Before you can use a variable, you must declare its data type and name. You can also initialize it by assigning a value to it. Figure 4-2 shows two ways you can do that.

First, you can use separate statements to declare and initialize a variable as shown in the first example in this figure. Second, you can use a single statement that declares the variable and assigns a value to it. This figure presents several examples that use this technique. Notice that the last example declares and initializes two variables with the same data type.

If you declare a variable without assigning a value to it, you should know that the variable is initialized to a default value. For example, a variable with a numeric data type is initialized to a value of 0. Similarly, a variable with a character data type is initialized to a value of '\0', which represents the null character. And a variable with a Boolean data type is initialized to a value of false.

You should also notice in the examples in this figure that the first word of each variable name starts with a lowercase letter, and the remaining words start with an uppercase letter. This is known as camel notation, and it’s a common coding convention in C++.

When you work with variables, you can assign a literal value, or literal, to the variable. For example, you can assign a literal value of 1 to an int variable. When you code a number that has a decimal point, such as 8.125, the C++ compiler assumes that you want that literal value to be a double value. As a result, if you want it to be interpreted as a float value, you need to code the letter f or F after the value.

You can use scientific notation to express the value of extremely large or small non-integer numbers. To use this notation, you code the letter e or E followed by a power of 10. For instance, 3.65e+9 is equal to 3.65 times 10^9 (or 3,650,000,000), and 3.65e-9 is equal to 3.65 times 10^-9 (or .00000000365). If you have a scientific or mathematical background, you’re already probably familiar with this notation. Otherwise, you probably won’t ever use this notation.

You can also assign a literal value to a variable with the char or wchar_t data type. To do that, you enclose the value in single quotes. To assign a literal value to a variable with the bool type, you can use the true and false keywords.

## How to declare and initialize constants

A constant stores a value that can’t be changed as the program executes. Many of the skills for declaring and initializing variables also apply to declaring and initializing constants. However, you always use a single statement to declare and initialize a constant, and that statement must begin with the const keyword. In addition, it’s a common coding convention to capitalize the first letter in each word of a constant, including the first word. This is known as Pascal notation.
