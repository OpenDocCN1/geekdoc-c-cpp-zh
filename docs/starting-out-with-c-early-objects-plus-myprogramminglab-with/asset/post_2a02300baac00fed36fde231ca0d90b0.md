
> NOTE: Although C++ allows you to use either an uppercase or lowercase L, the lowercase l looks too much like the number 1, so you should always use the uppercase L.

## Hexadecimal and Octal Constants (enrichment)

Programmers commonly express values in numbering systems other than decimal (or base 10). Hexadecimal (base 16) and octal (base 8) are popular because they make certain programming tasks more convenient than decimal numbers do.

By default, C++ assumes that all integer constants are expressed in decimal. You express hexadecimal numbers by placing 0x in front of them. (This is zero-x, not oh-x.) Here is how the hexadecimal number F4 would be expressed in C++:

```
0xF4
```

Octal numbers must be preceded by a 0 (zero, not oh). For example, the octal 31 would be written

```
031
```

> NOTE: You will not be writing programs for some time that require this type of manipulation. However, good programmers develop the skills for reading other people's source code. You may find yourself reading programs that use items like long integer, hexadecimal, or octal constants.

## Checkpoint

- 2.10 Which of the following are illegal C++ variable names, and why?
- x
- 99bottles
- july97
- theSalesFigureForFiscalYear98
- red
- grade_report

- 2.11 Is the variable name Sales the same as sales? Why or why not?

- 2.12 Refer to the data types listed in Table 2-6 for these questions.
- A) If a variable needs to hold numbers in the range 32 to 6,000, what data type would be best?
- B) If a variable needs to hold numbers in the range -40,000 to +40,000, what data type would be best?
- C) Which of the following integer constants use more memory, 20 or 20L?

- 2.13 Which integer data types can only hold non-negative values?

- 2.14 How would you combine the following variable definition and assignment statement into a single statement?

```
int apples;
apples = 20;
```

- 2.15 How would you combine the following variable definitions into a single statement?

```
int xcoord = 2;
int ycoord = -4;
int zcoord = 6;
```

## 2.8 Floating-Point Data Types

CONCEPT: Floating-point data types are used to define variables that can hold real numbers.

Whole numbers are not adequate for many jobs. If you are writing a program that works with dollar amounts or precise measurements, you need a data type that allows fractional values. In programming terms, these are called floating-point numbers.

Internally, floating-point numbers are stored in a manner similar to scientific notation. Take the number 47,281.97. In scientific notation this number is 4.728197 × 10⁴. (10⁴ is equal to 10,000, and 4.728197 × 10,000 is 47,281.97.) The first part of the number, 4.728197, is called the mantissa. The mantissa is multiplied by a power of 10.

Computers typically use E notation to represent floating-point values. In E notation, the number 47.28197 would be 4.728197E4. The part of the number before the E is the mantissa, and the part after the E is the power of 10. When a floating-point number is stored in memory, it is stored as the mantissa and the power of 10.

Table 2-7 shows other numbers represented in scientific and E notation.

| Decimal Notation | Scientific Notation | E Notation |
|---|---|---|
| 247.91 | 2.4791 × 10² | 2.4791E2 |
| 0.00072 | 7.2 × 10⁻⁴ | 7.2E-4 |
| 2,900,000 | 2.9 × 10⁶ | 2.9E6 |

In C++ there are three data types that can represent floating-point numbers. They are
float  
double  
long double  

The float data type is considered single precision. The double data type is usually twice as big as float, so it is considered double precision. As you’ve probably guessed, the long double is intended to be larger than the double. The exact sizes of these data types is dependent on the computer you are using. The only guarantees are

- A double is at least as big as a float.
- A long double is at least as big as a double.

Table 2-8 shows the sizes and ranges of floating-point data types usually found on PCs.

### Table 2-8 Floating-Point Data Types on PCs

| Data Type | Key Word | Size | Range | Significant Digits |
| :--- | :--- | :--- | :--- | :--- |
| Single precision | float | 4 bytes | Numbers between ±3.4E-38 and ±3.4E38 | 7 |
| Double precision | double | 8 bytes | Numbers between ±1.7E-308 and ±1.7E308 | 16 |
| Long double precision | long double | 8 bytes* | Numbers between ±1.7E-308 and ±1.7E308 | 16 |

*Some compilers use more than 8 bytes for long doubles. These allow greater ranges.

You will notice there are no unsigned floating-point data types. On all machines, variables of the float, double, and long double data type can store both positive and negative numbers. Program 2-11 uses floating-point data types.

### Program 2-11

```
// This program uses two floating-point data types, float and double.
#include <iostream>
using namespace std;

int main()
{
   float distance = 1.496E8;    // in kilometers
   double mass = 1.989E30;      // in kilograms

   cout << "The Sun is " << distance << " kilometers away.\n";
   cout << "The Sun's mass is " << mass << " kilograms.\n";
   return 0;
}
```

### Program Output

The Sun is 1.496e+008 kilometers away.
The Sun's mass is 1.989e+030 kilograms.

## Floating-Point Constants

Floating-point literals, commonly referred to as floating-point constants, may be expressed in a variety of ways. As shown in Program 2-11, E notation is one method. When you are writing numbers that are extremely large or extremely small, this will probably be the easiest way. E notation numbers may be expressed with an uppercase E or a lowercase e. Notice in the source code the constants were written as 1.496E8 and 1.989E30, but the program printed them as 1.496e+008 and 1.989e+030. The uppercase E and lowercase e are equivalent. The plus sign in front of the decimal exponent is also optional.

You can also express floating-point constants in decimal notation. The constant 1.496E8 could have been written as

149600000.0

Obviously the E notation is more convenient for lengthy numbers; but for numbers like 47.39, decimal notation is preferable to 4.739E1.

All of the following floating-point constants are equivalent:

```
1.496E8
1.496e8
1.496E+8
1.496e+8
149600000.0
```

Floating-point constants are normally stored in memory as doubles. Just in case you need to force a constant to be stored as a float, you can append the letter F or f to the end of it. For example, the following constants would be stored as float numbers:

```
1.2F
45.907f
```

> **NOTE:** Because floating-point constants are normally stored in memory as doubles, some compilers issue a warning message when you assign a floating-point constant to a float variable. For example, if num is a float, the following statement might cause the compiler to generate a warning message:
> 
> ```
> num = 14.725;
> ```
> 
> You can suppress the error message by appending the f suffix to the floating-point constant, as shown here:
> 
> ```
> num = 14.725f;
> ```

If you want to force a value to be stored as a long double, append an L to it, as shown here:

```
1034.56L
```

The compiler won't confuse this with a long integer because of the decimal point. A lowercase letter l can also be used to define a floating-point constant to be a long double, but an uppercase L is preferable, as the lowercase letter l is easily confused with the digit 1.

## Assigning Floating-Point Values to Integer Variables

When a floating-point value is assigned to an integer variable, the fractional part of the value (the part after the decimal point) is discarded. This occurs because an integer variable cannot hold any value containing decimals. For example, look at the following code.

```
int number;
number = 7.8;    // Assigns 7 to number
```

This code attempts to assign the floating-point value 7.8 to the integer variable number. Because this is not possible, the value 7 is assigned to number, and the fractional part is discarded. When part of a value is discarded in this manner, the value is said to be truncated.
