
## 2.1.3.2 Data types

'C' provides various data types to make it easy for a programmer to select a suitable data type as per the requirements of an application.

### Following are the three data types:

- Primitive data types
- Derived data types
- User-defined data types

![](img/0a230e3fcb691813838968ca88d5cd25_61_0.png)

Array, functions, pointers are derived data types. Structure, Union and Enumeration are user defined data types. 'C' language provides more extended versions of the above-mentioned primary data types. Each data type differs from one another in size and range.

Following table displays the size and range of each data type.

| Type | Size (bytes) | Format Specifier |
| :--- | :--- | :--- |
| int | at least 2, usually 4 | %d, %i |
| char | 1 | %c |
| float | 4 | %f |
| double | 8 | %lf |
| short int | 2 usually | %hd |
| unsigned int | at least 2, usually 4 | %u |
| long int | at least 4, usually 8 | %ld, %li |
| long long int | at least 8 | %lld, %lli |
| unsigned long int | at least 4 | %lu |
| unsigned long long int | at least 8 | %llu |
| signed char | 1 | %c |
| unsigned char | 1 | %c |
| long double | at least 10, usually 12 or 16 | %Lf |

Note: In C, there is no Boolean data type.

### 2.1.3.2.1 Integer data type

Integer is nothing but a whole number. The range for an integer data type varies from machine to machine. The standard range for an integer data type is -32768 to 32767.

An integer typically is of 2 bytes which means it consumes a total of 16 bits in memory. A single integer value takes 2 bytes of memory. An integer data type is further divided into other data types such as short int, int, and long int.

Each data type differs in range even though it belongs to the integer data type family. The size may not change for each data type of integer family.

The short int is mostly used for storing small numbers, int is used for storing averagely sized integer values, and long int is used for storing large integer values.

Whenever we want to use an integer data type, we have to place int before the identifier such as,

```
int age;
```

Here, age is a variable of an integer data type which can be used to store integer values.

### 2.1.3.2.2 Floating point data type

Like integers, in 'C' program we can also make use of floating-point data types. The 'float' keyword is used to represent the floating-point data type. It can hold a floating-point value which means a number is having a fraction and a decimal part. A floating-point value is a real number that contains a decimal point. Integer data type doesn't store the decimal part hence we can use floats to store decimal part of a value.

Generally, a float can hold up to 6 precision values. If the float is not sufficient, then we can make use of other data types that can hold large floating-point values. The data type double and long double are used to store real numbers with precision up to 14 and 80 bits respectively. While using a floating-point number a keyword float/double/long double must be placed before an identifier.

The valid examples are,

```
float division;
double BankBalance;
```

### 2.1.3.2.3 Character data type

Character data types are used to store a single character value enclosed in single quotes.

A character data type takes up to 1 byte of memory space.

Example:

```
char letter;
```

### 2.1.3.2.4 Void data type

A void data type doesn't contain or return any value. It is mostly used for defining functions in 'C'.

Example,

```
void displayData()
```

### Type declaration of a variable

```
int x = 10;
float salary = 13.48;
char letter = 'K';
```

## 2.1.3.3 Constants

Constants are the fixed values that never change during the execution of a program.
Following are the various types of constants:

### 2.1.3.3.1 Integer constants

An integer constant is nothing but a value consisting of digits or numbers. These values never change during the execution of a program. Integer constants can be octal, decimal and hexadecimal.

- 1. Decimal constant contains digits from 0-9 such as,

```
Example: - 111, 1234
```

Above are the valid decimal constants.

- 2. Octal constant contains digits from 0-7, and these types of constants are always preceded by 0.

```
Example: - 012, 065
```

Above are the valid octal constants.

- 3. Hexadecimal constant contains a digit from 0-9 as well as characters from A-F. Hexadecimal constants are always preceded by 0X.

```
Example: - 0X2, 0Xbcd
```

Above are the valid hexadecimal constants.

The octal and hexadecimal integer constants are very rarely used in programming with 'C'.

### 2.1.3.3.2 Character constants

A character constant contains only a single character enclosed within a single quote ('). We can also represent character constant by providing ASCII value of it.

```
Example: - 'A', '9'
```

Above are the examples of valid character constants.

### 2.1.3.3.3 String constants

A string constant contains a sequence of characters enclosed within double quotes ("").

```
Example: -"Hello", "Programming"
```

These are the examples of valid string constants.

### 2.1.3.3.4 Real Constants

Like integer constants that always contains an integer value. 'C' also provides real constants that contain a decimal point or a fraction value. The real constants are also called as floating-point constants. The real constant contains a decimal point and a fractional value.

```
Example: - 202.15, 300.00
```

These are the valid real constants in 'C'.

A real constant can also be written as,

```
Mantissa e Exponent
```

For example, to declare a value that does not change like the classic circle constant PI, there are two ways to declare this constant

- 1. By using the const keyword in a variable declaration which will reserve a storage memory

```
const double PI = 3.14;
```

- 2. By using the #define pre-processor directive which doesn't use memory for storage and without putting a semicolon character at the end of that statement

```
#define PI 3.14
```

### Summary

A constant is a value that doesn't change throughout the execution of a program.

A variable is an identifier which is used to store a value.

There are four commonly used data types such as int, float, char and a void.

Each data type differs in size and range from one another.

## 2.1.4 Console Input/output Operations: printf() and scanf()

C language provides us console input/output functions. As the name says, the console input/output functions allow us to -

- Read the input from the keyboard by the user accessing the console.
- Display the output to the user at the console.

C programming language provides many built-in functions to read any given input and to display data on screen when there is a need to output the result.

Note: These input and output values could be of any primitive data type.

### Console Input /Output Functions

| Type | Input | Output |
| :--- | :--- | :--- |
| char | scanf() | printf() |
| int | scanf() | printf() |
| float | scanf() | printf() |
| string | scanf() | printf() |

| Type | Input | Output |
| :--- | :--- | :--- |
| char | getch()\ngetche()\ngetchar() | putch()\nputchar() |
| int | - | - |
| float | - | - |
| string | gets() | puts() |

There are two kinds of console input/output functions -

- a. Formatted input/output functions.
- b. Unformatted input/output functions.

### a) Formatted input/output functions:

The functions which come under this category are printf( ) and scanf( ). They provide the flexibility to receive the input in some fixed format and to give the output in desired format.

The printf() function sends formatted output to the screen. For example,

### Output Functions:

### Example 1: C Output

```
#include <stdio.h>
int main()
{
// Displays the string inside quotations
printf("C Programming");
return 0;
}
```

### OUTPUT

C Programming

### Example 2: Integer Output

```
#include <stdio.h>
int main()
{
int testInteger = 5;
printf("Number = %d", testInteger);
return 0;
}
```

### OUTPUT

```
Number = 5
```

We use %d format specifier to print int types. Here, the %d inside the quotations will be replaced by the value of testInteger.

### Example 3: float and double Output

```
#include <stdio.h>
int main()
{
    float number1 = 13.5;
    double number2 = 12.4;
    printf("number1 = %f\n", number1);
    printf("number2 = %lf", number2);
    return 0;
}
```

### OUTPUT

```
number1 = 13.500000
number2 = 12.400000
```

To print float, we use %f format specifier. Similarly, we use %lf to print double values.

### Example 4: Print Characters

```
#include <stdio.h>
int main()
{
    char chr = 'a';
    printf("character = %c", chr);
    return 0;
}
```

### OUTPUT

```
character = a
```

To print char, we use %c format specifier.

### Input Functions:

In C programming, scanf() is one of the commonly used functions to take input from the user. The scanf() function reads formatted input from the standard input such as keyboards.
