
we'd see the decimal value (printed by %d) of the character 'A', followed by the character (whatever it is) which happens to have the decimal value 97.

You have to be careful when calling printf(). It has no way of knowing how many arguments you've passed it or what their types are other than by looking for the format specifiers in the format string. If there are more format specifiers (that is, more % signs) than the arguments, or if the arguments have the wrong types for the format specifiers, printf() can misbehave badly, often printing nonsense numbers or (even worse) numbers which mislead you into thinking that some other part of your program is broken.

Because of some automatic conversion rules which we haven't covered yet, you have a small amount of latitude in the types of the expressions you pass as arguments to printf(). The argument for %c may be of type char or int, and the argument for %d may be of type char or int. The string argument for %s may be a string constant, an array of characters, or a pointer to some characters. Finally, the arguments corresponding to %e, %f, and %g may be of types float or double. But other combinations do not work reliably: %d will not print a long int or a float or a double; %ld will not print an int; %e, %f, and %g will not print an int.

### Self Assessment Questions

- 15. The ______ string consists of control characters, whitespace characters, and non-whitespace characters.
- 16. The control string used to read a hexadecimal character is ______.
- 17. scanf() functions needs address of the data item to be read as the argument. (True/False)
- 18. The output of the following statement is ______. printf("%d %o %x\n", 64, 10, 75);
- 19. To print an int argument in octal, you can use ______ format string.

- 20. The output of the following program segment is ______. int a=97;
printf("%c", a);

## 3.8 The gets() and puts() functions

gets() and puts() functions facilitate the transfer of strings between the computer and the standard input/output devices. Each of these functions accepts a single argument. The argument must be a data item that represents a string (an array of characters). The string may include whitespace characters. In the case of gets(), the string will be entered from the keyboard, and will terminate with a newline character (i.e. a string will end when the user presses the RETURN key).

Example: Reading and writing a line of text.

```
#include <stdio.h>
main()
{
char line[80];
gets(line);
puts(line);
}
```

This program uses gets() and puts() functions rather than scanf() and printf(), to transfer the line of text into and out of the computer.

### Self Assessment Questions

- 21. gets() is a formatted input statement. (True/False)

- 22. The argument for a gets() and puts() functions are _________ variables.
- 23. Using gets() function, you cannot include whitespace characters in the input string. (True/False)

## 3.9 Interactive Programming

Creating interactive dialog between the computer and the user is a modern style of programming. These dialogs usually involve some form of question-answer interaction, where the computer asks the questions and the user provides the answer, or vice versa.

In C, such dialogs can be created by alternate use of the scanf() and printf() functions.

### Program 3.8: Program to calculate the simple interest

```
#include <stdio.h>
main()
{
/* Sample interactive program*/
float principle, rate, time, interest;
printf(" Please enter the principle amount: ");
scanf("%f", &principle);
printf(" Please enter the rate of interest: ");
scanf("%f", &rate);
printf(" Please enter the period of deposit: ");
scanf("%f", &time);
interest=principle*rate*time/100.0;
printf("Principle=%7.2f\n", principle);
printf("Rate of interest=%5.2f\n",rate);
printf("Period of deposit=%5.2f\n", time);
printf("Interest=%7.2f\n", interest);
}
```

Execute the above program and observe the result.

## 3.10 Summary

Floating point (or real) numbers are stored in 32-bit (on all 16-bit and 32-bit machines), with 6 digits of precision. Floating point numbers are defined in C by the keyword **float**. When the accuracy provided by a **float** number is not sufficient, the type **double** can be used to define the number. Characters are usually stored in 8 bits (one byte) of internal storage. Like integer data type other data types also offer extended data types such as **long double** and **signed char**. C permits mixing of constants and variables of different types in an expression, but during evaluation it adheres to very strict rules of type conversion. When one of the operands is real and the other is integer, the expression is called a mixed-mode arithmetic expression. There are instances when we want to force a type conversion in a way that is different from the automatic conversion. That is, by using type cast operator. All keywords have fixed meanings and these meanings cannot be changed.

**getchar()**, **putchar()**, **scanf()**, **printf()**, **gets()** and **puts()** are the commonly used input/output functions in C. These functions are used to transfer of information between the computer and the standard input/output devices. **getchar()** and **putchar()** are the two functions to read and write single character. **scanf()** and **printf()** are the two formatted input/output functions. These functions can handle characters, numerical values and strings as well. **gets()** and **puts()** functions are used to handle strings. **scanf()**, **printf()**, **gets()** and **puts()** functions are used in interactive programming.

## 3.11 Terminal Questions

- 1. Which of the following arithmetic expressions are valid? If valid, give the value of the expression; otherwise give reason.
   - a) 7.5 % 3
   - b) 14 % 3 + 7 % 2
   - c) 21 % (int) 4.5
   - d) 15.25 + - 5.0

- 2. Find errors, if any, in the following declaration statements:
```
Int x;
float letter, DIGIT;
double = p, q
exponent alpha, beta;
m,n,z:INTEGER

short char c;
long int m; count;
long float temp;
```

- 3. What would be the value of x after execution of the following statements?
```
int x, y = 10;
char z = 'a';
x = y + z;
```

- 4. The ______ chars have values from -128 to 127.

- 5. What are the commonly used input/output functions in C? How are they accessed?
- 6. Distinguish between **getchar()** and **putchar()** functions?
- 7. When entering a string using **scanf()** function, how can a single string which includes whitespace characters be entered?
- 8. Distinguish between **gets()** and **scanf()** functions.

- 9. A C program contains the following statements:

```
#include <stdio.h>
int i, j, k;
```

Write an appropriate **scanf()** function to enter numerical values for i, j and k assuming
   - a) The values for i, j and k will be decimal integers
   - b) The value for i will be a decimal integer, j an octal integer and k a hexadecimal integer.
   - c) The values for i and j will be hexadecimal integers and k will be an octal integer.

## 3.12 Answers to Self Assessment Questions

- 1. False
- 2. 64
- 3. True
- 4. long int
- 5. 2.2
- 6. True
- 7. 0
- 8. 35
- 9. %c
- 10. False
- 11. Lowercase
- 12. False
- 13. False
- 14. EOF
- 15. Control
- 16. %x
- 17. True
- 18. 64, 12, 4B
- 19. %o
- 20. a
- 21. False
- 22. String
- 23. False

## 3.13 Answers to Terminal Questions

- 1. a) invalid, because % can be used only with integers.
   b) valid, answer is 3
   c) valid, answer is 1
   d) valid, answer is 10.25

- 2. Errors in the following statements

- i) Int x;
  Can be written as
  int x;

- ii) double = p, q
  Can be written as
  double p,q;

- iii) exponent alpha, beta;
  There is no data type exponent in C.

- iv) m,n,z:INTEGER
  Can be written as
  int m,n,z;

- v) short char c;
  There is no data type short char in C.

- vi) long int m; count;
  Can be written as
  long int m,count;

- vii) long float temp;
  There is no data type long float in C
