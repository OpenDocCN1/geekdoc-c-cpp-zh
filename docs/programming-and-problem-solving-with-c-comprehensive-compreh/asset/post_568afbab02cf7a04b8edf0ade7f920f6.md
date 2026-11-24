
```
Set monthlyInterest to YEARLY_INTEREST divided by 12
Set numberOfPayments to NUMBER_OF_YEARS times 12
Set payment to (LOAN_AMOUNT * pow(1+monthlyInterest,
numberOfPayments) * monthlyInterest) / (pow(1+monthlyInterest,
numberOfPayments) - 1)
```

Now all that is left is to print out the answer in a clear, concise format. Let's use a precision of 2 for the floating-point values and a fixed format.

```
Output Results

Print "For a loan amount of "LOAN_AMOUNT" with an interest rate of
"YEARLY_INTEREST" and a "NUMBER_OF_YEARS "year mortgage,"
Print "your monthly payments are $"payment"."
```

From the algorithm, we can create tables of constants and variables to help us write the declarations for the program.

## CONSTANTS

| Name | Value | Function |
| :--- | :--- | :--- |
| LOAN_AMOUNT | 50000.00 | Amount of the loan |
| YEARLY_INTEREST | 0.0524 | Yearly interest rate |
| NUMBER_OF_YEARS | 7 | Number of years |

## VARIABLES

| Name | Data Type | Description |
| --- | --- | --- |
| monthlyInterest | float | Monthly interest rate |
| numberOfPayments | int | Total number of payments |
| payment | float | Monthly payment |

```
// Mortgage Payment Calculator program
// This program determines the monthly payments on a mortgage given
// the loan amount, the yearly interest, and the number of years.
//*******************************************************************
#include <iostream>             // Access cout
#include <cmath>                // Access power function
#include <iomanip>              // Access manipulators
using namespace std;
const float LOAN_AMOUNT = 50000.00;   // Amount of the loan
const float YEARLY_INTEREST = 0.0524; // Yearly interest rate
const int NUMBER_OF_YEARS = 7;        // Number of years
int main()
{
   // Local variables
   float monthlyInterest;        // Monthly interest rate
   int numberOfPayments;         // Total number of payments
   float payment;                // Monthly payment
   // Calculate values
   monthlyInterest = YEARLY_INTEREST / 12;
   numberOfPayments = NUMBER_OF_YEARS * 12;
   payment = (LOAN_AMOUNT * pow(1 + monthlyInterest, numberOfPayments)
              * monthlyInterest)/
             (pow(1 + monthlyInterest, numberOfPayments) - 1 );
   // Output results
   cout << fixed << setprecision(2) << "For a loan amount of "
        << LOAN_AMOUNT << " with an interest rate of "
        << YEARLY_INTEREST << " and a " << NUMBER_OF_YEARS
        << " year mortgage, " << endl;
   cout << " your monthly payments are $ " << payment
        << "." << endl;
   return 0;
}
```

Output:

```
For a loan amount of 50000.00 with an interest rate of 0.05 and a 7 year mortgage,
your monthly payments are $712.35.
```

Something looks strange about the output: The interest should be 0.0524, not 0.05. The decision to use a precision of 2 was correct for dollars and cents, but not for interest rates, which are rarely whole percentages. You are asked to make this correction in Case Study Follow-Up Exercise 1.

## Testing and Debugging

- 1. An **int** constant other than 0 should not start with a zero. If it starts with a zero, it is an octal (base-8) number.
- 2. Watch out for integer division. The expression **47 / 100** yields 0, the integer quotient. This is one of the major sources of erroneous output in C++ programs.
- 3. When using the **/** and **%** operators, remember that division by zero is not allowed.
- 4. Double-check every expression against the precedence rules to be sure that the operations are performed in the desired order.
- 5. Avoid mixing integer and floating-point values in expressions. If you must mix them, consider using explicit type casts to reduce the chance of mistakes.
- 6. For each assignment statement, check that the expression result has the same data type as the variable to the left of the assignment operator (**=**). If not, consider using an explicit type cast for clarity and safety. Also, remember that storing a floating-point value into an **int** variable truncates the fractional part.
- 7. For every library function you use in your program, be sure to **#include** the appropriate header file.
- 8. Examine each call to a library function to confirm that you have the right number of arguments and that the data types of the arguments are correct.
- 9. With the **string** type, positions of characters within a string are numbered starting at 0, not 1.
- 10. If the cause of an error in a program is not obvious, leave the computer and study a printed listing. Change your program only after you understand the source of the error.

## Summary

C++ provides several built-in numeric data types, of which the most commonly used are **int** and **float**. The integral types are based on the mathematical integers, but the computer limits the range of integer values that can be represented. The floating-point types are based on the mathematical notion of real numbers. As with integers, the computer limits the range of floating-point numbers that can be represented. Also, it limits the number of digits of precision in floating-point values. We can write literals of type **float** in several forms, including scientific (E) notation.

Much of the computation of a program is performed in arithmetic expressions. Expressions can contain more than one operator. The order in which the operations are performed is determined by precedence rules. In arithmetic expressions, multiplication, division, and modulus are performed first, followed by addition and subtraction. Multiple binary (two-operand) operations of the same precedence are grouped from left to right. You can use parentheses to override the precedence rules.

Expressions may include function calls. C++ supports two kinds of functions: value-returning functions and void functions. A value-returning function is called by writing its name and argument list as part of an expression. A void function is called by writing its name and argument list as a complete C++ statement.

The C++ standard library is an integral part of every C++ system. It contains many prewritten data types, functions, and other items that any programmer can use. These items are accessed by using **#include** directives to the C++ preprocessor, which then inserts the appropriate header files into the program.

In output statements, the **setw**, **showpoint**, **fixed**, and **setprecision** manipulators can be used to control the appearance of values in the output. These manipulators do not affect the values actually stored in memory—only their appearance when displayed on the output device.

Not only should the output produced by a program be easy to read, but the format of the program itself should also be clear and readable. C++ is a free-format language. Using a consistent style that incorporates indentation, blank lines, and spaces within lines will help you (and other programmers) understand and work with your programs.

The **string** type provides a collection of useful functions that can be applied to strings: **length** and **size** return the number of characters in a string, **find** looks for a substring within a larger string, and **substr** returns a specified substring of a string. The **char** type provides two functions, **toupper** and **tolower**, that allow the user to force a character to be uppercase or lowercase, respectively. Characters within a string can be accessed by using the **at** function.

## Quick Check Answers

- 3.2.1 char, short, int, and long
- 3.2.2 integer values (whole numbers without a fractional part).
- 3.2.3 unsigned
- 3.2.4 smallest: char or unsigned char; largest: long or unsigned long.
- 3.2.5 smallest: long; largest: unsigned long.
- 3.2.6 The result is integer overflow.
- 3.2.7 The floating-point type.
- 3.2.8 float, double, long double.
- 3.2.9 3.504E12
- 3.3.1 const float PI = 3.14159.
- 3.3.2 int
- 3.3.3 The declarations are exactly the same, except that we use the reserved word int or float instead of string, and we assign a numerical value to the constant rather than a string value.
- 3.4.1 37 % 7 = 2
- 3.4.2 An error.
- 3.4.3 A special infinity value displayed as “inf”.
- 3.4.4 It adds 1 to the value of the variable num.
- 3.5.1 The fractional part is truncated.
- 3.5.2 Unary + and - =
- 3.5.3 Binary + and -.
- 3.5.4 Parentheses ( )
- 3.5.5 Type casting
- 3.5.6 x = int(y + 1.25).
- 3.5.7 float percentage = (float(score) / float(total)) * 100.0;
- 3.5.8 27 + (8 * 6) – (44 % 5) = 27 + 48 – 4 = 71
- 3.6.1 They appear in the call to a function, between parentheses, and are used to pass data to or from a function.
- 3.6.2 sqrt(17.5)
- 3.6.3 A void function call appears as a separate statement rather than being part of an expression.
- 3.6.4 It puts main temporarily on hold.
- 3.6.5 Libraries contain commonly used functions so programmers do not need to start from scratch.
- 3.6.6 They use the #include directive to get access to the library.
- 3.7.1 True.
- 3.7.2 setprecision
- 3.7.3 iomanip
- 3.7.4 It lets us control how many character positions the next data item should occupy when it is output.
- 3.7.5 It forces a decimal point to be displayed in subsequent floating-point output.
- 3.7.6 scientific
- 3.8.1 “I shall be pedagogic My friend.”
- 3.8.2 I'
- 3.8.3 0
- 3.8.4 follow.

## Exam Preparation Exercises

- 1. The integer and floating-point types in C++ are considered (simple, address, structured) data types. (Circle one)
- 2. What are the four integral types in C++? List them in order of size, from smallest to largest.
- 3. What is the result if the computer tries to calculate a value that is larger than the maximum integer allowed for a given integral type?
- 4. In a floating-point value, what does it mean when the letter E appears as part of a number?

- 5. Label each of the following as an integer or floating-point declaration, and indicate whether it is a constant or a variable declaration.

| | Integer / Floating Point | Constant / Variable |
|---|---|---|
| a. const int tracksOnDisk = 17; | | |
| b. float timeOfTrack; | | |
| c. const float maxTimeOnDisk = 74.0; | | |
| d. short tracksLeft; | | |
| e. float timeLeft; | | |
| f. long samplesInTrack; | | |
| g. const double sampleRate = 262144.5; | | |

- 6. What are the two meanings of the / operator?

- 7. What is the result of each of the following expressions?
- a. 27 + 8 / 5 – 7
- b. 27.0 + 8.0 / 5.0 – 7.0
- c. 25 % 7 + 9.0
