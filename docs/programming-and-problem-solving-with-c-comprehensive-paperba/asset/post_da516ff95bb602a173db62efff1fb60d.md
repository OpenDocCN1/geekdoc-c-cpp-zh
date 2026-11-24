
In output statements, the setw, showpoint, fixed, and setprecision manipulators can be used to control the appearance of values in the output. These manipulators do not affect the values actually stored in memory—only their appearance when displayed on the output device.

Not only should the output produced by a program be easy to read, but the format of the program itself should also be clear and readable. C++ is a free-format language. Using a consistent style that incorporates indentation, blank lines, and spaces within lines will help you (and other programmers) understand and work with your programs.

The string type provides a collection of useful functions that can be applied to strings: length and size return the number of characters in a string, find looks for a substring within a larger string, and substr returns a specified substring of a string. The char type provides two functions, toupper and tolower, that allow the user to force a character to be uppercase or lowercase, respectively. Characters within a string can be accessed by using the at function.

## Quick Check Answers

- 3.2.1 char, short, int, and long
- 3.2.2 integer values (whole numbers without a fractional part).
- 3.2.3 unsigned
- 3.2.4 smallest: char or unsigned char; largest: long or unsigned long.
- 3.2.5 smallest: long; largest: unsigned long.
- 3.2.6 The result is integer overflow.
- 3.2.7 The floating-point type,
- 3.2.8 float, double, long double.
- 3.2.9 3.504123.1
- const float PI = 3.14159;
- 3.2.10 int
- 3.3.3 The declarations are exactly the same, except that we use the reserved word const.
- 3.3.4 A string is a sequence of zero or more characters enclosed in double quotation marks.
- 3.3.5 The value of the expression 3.4137 * 7 + 2
- 3.4.2 A string is a special infinity value displayed as “inf”.
- 3.4.4 It adds 1 to the value of the variable num.
- 3.5.1 The fractional part is truncated.
- 3.5.2 Unary + and -.
- 3.5.3 Binary + and -.
- 3.5.4 Parentheses ()
- 3.5.5 Typing (3.56 + x) * (1 + 1.25);
- 3.5.7 Float percentage = (float(score) / float(total)) * 100.0;
- 3.5.8 2 * (8 + 6) - (44 % 5) = 27 + 48 - 4 = 71
- 3.6.1 They appear in the same order as they appear in the input, and are used to pass data to or from a function.
- 3.6.2 (17.17)
- 3.6.3 A void function cannot appear as a separate statement; it can appear only as part of an expression.
- 3.6.4 A function maintains temporarily on hold.
- 3.6.5 Libraries contain commonly used functions for programmers do not need to start from scratch.
- 3.6.6 They use the #include directive to get access to the library.
- 3.7.1 True.
- 3.7.2 setprecision
- 3.7.3 (format)
- 3.7.4 Let us check how many character positions the next data item should occupy when it is output.
- 3.7.5 force a decimal point to be displayed in subsequent floating-point output.
- 3.7.6 scientific
- 3.8.1 It will be printed by friend.
- 3.8.2 11.
- 3.8.3 0
- 3.8.4 lower.

## Exam Preparation Exercises

- 1. The integer and floating-point types in C++ are considered (simple, address, structured) data types. (Circle one)
- 2. What are the four integral types in C++? List them in order of size, from smallest to largest.
- 3. What is the result if the computer tries to calculate a value that is larger than the maximum integer allowed for a given integer type?
- 4. In a floating-point value, what does it mean when the letter E appears as part of a number?
- 5. Label each of the following as an integer or floating-point declaration, and indicate whether it is a constant or a variable declaration.

| | Integer / Floating Point | Constant / Variable |
|---|---|---|
| a. const int tracksOnDisk = 17; | | |
| b. float timeOfTrack; | | |
| c. const float maxTimeOnDisk = 74.0; | | |
| d. short tracksLeft; | | |
| e. float timeleft; | | |
| f. long samplesInTrack; | | |
| g. const double sampleRate = 262144.5; | | |

- 6. What are the two meanings of the / operator?
- 7. What is the result of each of the following expressions?
  - a. 27 + 8 / 5 - 7
  - b. 27.0 + 8.0 / 5.0 - 7.0
  - c. 25 % 7 + 9.0
  - d. 17++
  - e. int(15.0 + 12.0 * 2.2 - 3 * 7)
  - f. 23-
  - g. 18 / 1.0
- 8. List the following operators in the order of highest precedence to lowest precedence. If a set of operators has the same precedence, write them enclosed in square brackets within the ordered list.
  - * + % / - unary- ()
- 9. The increment and decrement operators can either precede or follow their operand. True or false?
- 10. Match the following terms to the definitions given below.
  - a. Unary operator
  - b. Binary operator
  - c. Type coercion
  - d. Type casting
  - e. Mixed type expression
  - f. Argument list
  - g. Void function
  - i. A computation involving both floating-point and integer values
  - ii. An operator with two operands
  - iii. A function that is called as a separate statement
  - iv. Explicitly changing a value of one type into another
  - v. The values that appear between the parentheses in a function call
  - vi. An operator with just one operand
  - vii. Implicitly changing a value of one type into another
- 11. The statement count = count + 1; is equivalent to which C++ operator?
- 12. How do you write a C++ cast operation?
- 13. Is main a value-returning function or a void function?
- 14. Show precisely what the following statement outputs:
cout << setw(6) << showpoint << setprecision(2) << 215.0;
- 15. The prefix and postfix forms of the increment operator (++) always behave the same way. We can use them interchangeably anywhere in C++ code. True or false? Explain your answer.
- 16. Which data type do we use to declare a variable to hold the result of applying the length function to a string?
- 17. Given that the string variables str1 and str2 contain
  "you ought to start with logic"
  and
  "ou"
  respectively, what is the result of each of the following expressions?
  - a. str1.length()
  - b. str1.find(str2)
  - c. str1.substr(4, 25)
  - d. str1.substr(4, 25).find(str2)
  - e. str1.substr(str1.find("logic"), 3)
  - f. str1.substr(24, 5).find(str2.substr(0, 1))
  - g. str1.find("end")
- 18. What does the manipulator fixed do?
- 19. What does the function toupper do?
- 20. What does the function tolower do?

## Programming Warm-Up Exercises

- 1. Write an expression to convert a time stored in the int variables hours, minutes, and seconds into the number of seconds represented by the time. For example, if hours contains 2, minutes contains 20, and seconds contains 12, then the result of your expression should be 8412.
- 2. Given an int variable days that contains a number of days:
  - a. Write an expression that gives the number of whole weeks corresponding to days. For example, if days contains 23, then the number of whole weeks is 3.
  - b. Write an expression that gives the number of days remaining after taking the whole weeks out of the value in days. For example, if days contains 23, then the number of days remaining after 3 whole weeks is 2.
- 3. Given int variables called dollars, quarters, dimes, nickels, and pennies, write an expression that computes the total amount of the money represented in the variables. The result should be an integer value representing the number of pennies in the total.
- 4. Given the same variables as in Exercise 3, compute the total but store it in a floating-point variable so that the integral part is dollars and the fractional part is cents.
- 5. Write an assignment statement that adds 3 to the value in int variable count.
- 6. Write expressions that implement the following formulas.
  - a. 3X + Y
  - b. A^2 + 2B + C
  - c. \(\left( \frac{A + B}{C - D} \right) \times \left( \frac{X}{Y} \right)\)
  - d. \(\frac{A^2 + 2B + C}{D} \frac{XY}{}\)
  - e. \(\sqrt{A - B}\)
  - f. \(X^{-\cot(y)}\)
- 7. Write a series of assignment statements that find the first three positions of the string "and" in a string variable sentence. The positions should be stored in int variables called first, second, and third. You may declare additional variables if necessary. The contents of sentence should remain unchanged.
- 8. Write an assignment statement to find the first blank in a string variable called name. Store the result plus one in the int variable startOfMiddle.
- 9. Write an output statement that prints the value in float variable money in eight spaces on the line, with a leading dollar sign ($), and two digits of decimal precision.
- 10. Write an output statement that prints the value in double variable distance in 15 spaces on a line with 5 digits of decimal precision.
- 11. If you include the header file <climits> in a program, the constants INT_MAX and INT_MIN are provided, which give the highest and lowest int values that can be represented. Write the include statement for this file as well as an output statement that displays the two values, identified with appropriate labels.
- 12. Write the statement that accesses the third character in string variable myString.
- 13. Write the statement that changes the char variable letter to lowercase.
- 14. Write the statement that changes the char variable letter to uppercase.
- 15. Complete the following C++ program. The program should compute and output the Celsius value corresponding to the given Fahrenheit value.

```
//********************************************************
// Celsius program
// This program outputs the Celsius temperature
// corresponding to a given Fahrenheit temperature
//********************************************************
#include <iostream>
using namespace std;
int main()
{
    const float FAHRENHEIT = 72.0;
```

## Programming Problems

- 1. Write a C++ program that computes and outputs the volume of a cone, given the diameter of its base and its height. The formula for computing the cone's volume is:
- 1/3 * π * Radius² * Height
- Be sure to use proper formatting and appropriate comments in your code. The output should be labeled clearly.
