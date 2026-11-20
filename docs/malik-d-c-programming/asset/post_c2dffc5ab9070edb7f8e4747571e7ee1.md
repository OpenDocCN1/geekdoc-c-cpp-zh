
## TABLE 6-1 Predefined Functions (continued)

| Function | Header File | Purpose | Parameter(s) Type | Result |
| :--- | :--- | :--- | :--- | :--- |
| floor(x) | <cmath> | Returns the largest whole number that is not greater than x:floor (45.67) = 45.00 | double | double |
| islower(x) | <cctype> | Returns 1 (true) if x is a lowercase letter, otherwise, it returns 0 (false); islower ('h') is 1 (true) | int | int |
| isupper(x) | <cctype> | Returns 1 (true) if x is an uppercase letter, otherwise, it returns 0 (false); isupper ('K') is 1 (true) | int | int |
| pow(x, y) | <cmath> | Returns x^y; if x is negative, y must be a whole number: pow (0.16, 0.5) = 0.4 | double | double |
| sqrt(x) | <cmath> | Returns the nonnegative square root of x; x must be nonnegative: sqrt (4.0) = 2.0 | double | double |
| tolower(x) | <cctype> | Returns the lowercase value of x if x is uppercase; otherwise, it returns x | int | int |
| toupper(x) | <cctype> | Returns the uppercase value of x if x is lowercase; otherwise, it returns x | int | int |

To use predefined functions in a program, you must include the header file that contains the function's specification via the include statement. For example, to use the function pow, the program must include:

```
#include <cmath>
```

Example 6-1 shows you how to use some of the predefined functions.

## EXAMPLE 6-1

```
// How to use predefined functions.
#include <iostream>        //Line 1
#include <cmath>           //Line 2
#include <cctype>          //Line 3
#include <iomanip>         //Line 4

using namespace std;       //Line 5

int main()                 //Line 6
{                          //Line 7
   int num;                //Line 8
   double firstNum, secondNum; //Line 9
   char ch = 'T';          //Line 10

   cout << fixed << showpoint << setprecision (2)
        << endl;           //Line 11

   cout << "Line 12: Is " << ch
        << " a lowercase letter? "
        << islower(ch) << endl; //Line 12
   cout << "Line 13: Uppercase a is "
        << static_cast<char> (toupper('a')) << endl; //Line 13

   cout << "Line 14: 4.5 to the power 6.0 = "
        << pow(4.5, 6.0) << endl; //Line 14

   cout << "Line 15: Enter two decimal numbers: "; //Line 15
   cin >> firstNum >> secondNum; //Line 16
   cout << endl;           //Line 17

   cout << "Line 18: " << firstNum
        << " to the power of " << secondNum
        << " = " << pow(firstNum, secondNum) << endl; //Line 18

   cout << "Line 19: 5.0 to the power of 4 = "
        << pow(5.0, 4) << endl; //Line 19

   firstNum = firstNum + pow(3.5, 7.2); //Line 20
   cout << "Line 21: firstNum = " << firstNum << endl; //Line 21

   num = -32;              //Line 22
   cout << "Line 23: Absolute value of " << num
        << " = " << abs(num) << endl; //Line 23

   cout << "Line 24: Square root of 28.00 = "
        << sqrt(28.00) << endl; //Line 24

   return 0;               //Line 25
}                          //Line 26
```

### Sample Run: In this sample run, the user input is shaded.

```
Line 12: Is T a lowercase letter? 0
Line 13: Uppercase a is A
Line 14: 4.5 to the power 6.0 = 8303.77
Line 15: Enter two decimal numbers: 24.7 3.8
Line 18: 24.70 to the power of 3.80 = 195996.55
Line 19: 5.0 to the power of 4 = 625.00
Line 21: firstNum = 8290.60
Line 23: Absolute value of -32 = 32
Line 24: Square root of 28.00 = 5.29
```

This program works as follows. The statements in Lines 1 to 4 include the header files that are necessary to use the functions used in the program. The statements in Lines 8 to 10 declare the variables used in the program. The statement in Line 11 sets the output of decimal numbers in fixed decimal format with two decimal places. The statement in Line 12 uses the function `islower` to determine and output whether ch is a lowercase letter. The statement in Line 13 uses the function `toupper` to output the uppercase letter that corresponds to 'a', which is `A`. Note that the function `toupper` returns an `int` value. Therefore, the value of the expression `toupper('a')` is 65, which is the ASCII value of 'A'. To print the character `A` rather than the value 65, you need to apply the cast operator as shown in the statement in Line 13. The statement in Line 14 uses the function `pow` to output 4.5^6.0. In C++ terminology, it is said that the function `pow` is called with the parameters 4.5 and 6.0. The statements in Lines 15 to 17 prompt the user to enter two decimal numbers and store the numbers entered by the user in the variables `firstNum` and `secondNum`. In the statement in Line 18, the function `pow` is used to output `firstNum^secondNum`. In this case, the function `pow` is called with the parameters `firstNum` and `secondNum` and the values of `firstNum` and `secondNum` are passed to the function `pow`. The other statements have similar meanings. Once again, note that the program includes the header files `cctype` and `cmath`, because it uses the functions `islower`, `toupper`, `pow`, `abs`, and `sqrt` from these header files.

## User-Defined Functions

As Example 6-1 illustrates, using functions in a program greatly enhances the program's readability because it reduces the complexity of the function `main`. Also, once you write and properly debug a function, you can use it in the program (or different programs) again and again without having to rewrite the same code repeatedly. For instance, in Example 6-1, the function `pow` is used more than once.

Because C++ does not provide every function that you will ever need and designers cannot possibly know a user's specific needs, you must learn to write your own functions. User-defined functions in C++ are classified into two categories:

- **Value-returning functions**—functions that have a return type. These functions return a value of a specific data type using the return statement, which we will explain shortly. Note that the function main has used a return statement to return the value 0 in every program we’ve seen so far.
- **Void functions**—functions that do not have a return type. These functions do not use a return statement to return a value.

We will first discuss value-returning functions. Many of the concepts discussed in regard to value-returning functions also apply to void functions.

### Value-Returning Functions

The previous section introduced some predefined C++ functions such as pow, abs, islower, and toupper. These are examples of value-returning functions. To use these functions in your programs, you must know the name of the header file that contains the functions’ specification. You need to include this header file in your program using the include statement and know the following items:

- 1. The name of the function
- 2. The parameters, if any
- 3. The data type of each parameter
- 4. The data type of the value computed (that is, the value returned) by the function, called the type of the function

Because a value-returning function returns only one value, the natural thing for you to do is to use the value in one of three ways:

- Save the value for further calculation. For example, x = pow(3.0, 2.5);
- Use the value in some calculation. For example, area = PI * pow(radius, 2.0);
- Print the value. For example, cout << abs(-5) << endl;

This suggests that a value-returning function is used:

- In an assignment statement.
- As a parameter in a function call.
- In an output statement.

That is, a value-returning function is used (called) in an expression.

Before we look at the syntax of a user-defined, value-returning function, let us consider the things associated with such functions. In addition to the four properties described previously, one more thing associated with functions (both value-returning and void):

- 5. The code required to accomplish the task

The first four properties form what is called, the heading of the function (also called the function header); the fifth property is called the body of the function. Together, these
