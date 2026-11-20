
(b) Which of the following are correctly formed #define statements?

```c
#define INCH_PER_FEET 12
#define SQR(X) (X * X)
#define SQR(X) X * X
#define SQR(X) (X * X)
```

(c) State True or False:

- 1. A macro must always be written in capital letters.
- 2. A macro must always be accommodated in a single line.
- 3. After preprocessing when the program is sent for compilation the macros are removed from the expanded source code.
- 4. Macros with arguments are not allowed.
- 5. In a macro call the control is passed to the macro.

(d) A header file is:

- 1. A file that contains standard library functions
- 2. A file that contains function declarations and macros
- 3. A file that contains user-defined functions
- 4. A file that is present in current working directory

(e) All macro substitutions in a program are done:

- 1. Before compilation of the program
- 2. After compilation of the program
- 3. During execution of the program
- 4. During linking of the program

## [B] What will be the output of the following programs?

```c
(a) #include <stdio.h>
int main()
{
    int i = 2;
    #ifdef DEF
    i *= i;
    #else
    printf("%d\n", i);
    #endif
    return 0;
}
```

```c
(b) #include <stdio.h>
#define PRODUCT(X) (X * X)

int main()
{
    int i = 3, j, k, l;
    j = PRODUCT(i + 1);
    k = PRODUCT(i++);
    l = PRODUCT(++i);
    printf("%d %d %d %d\n", i, j, k, l);
    return 0;
}
```

```c
#include <stdio.h>
#define PI 3.14
#define AREA(X, y, z) (PI * x * x + y * z);
int main()
{
    float a = AREA(1, 5, 8);
    float b = AREA(1.5, 8, 5);
    printf(" a = %f\n", a);
    printf(" b = %f\n", b);
    return 0;
}
```

## [C] Attempt the following questions:

- (a) If a macro is not getting expanded as per your expectation, how will you find out how it is being expanded by the preprocessor?
- (b) Write macro definitions for the following:
  - 1. To find arithmetic mean of two numbers.
  - 2. To find absolute value of a number.
  - 3. To convert an uppercase alphabet to lowercase.
  - 4. To obtain the biggest of three numbers.
- (c) Write macro definitions with arguments for calculation of Simple Interest and Amount. Store these macro definitions in a file “interest.h”. Include this file in your program, and use the macro definitions for calculating Simple Interest and Amount.

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_228_0.png)

Preprocessor expands the source code as per the preprocessor directives used in it.

| 1) Macro Expansion | 2) File Inclusion |
|---|---|
| 3) Conditional Compilation | 4) Miscellaneous Directives |

- `#include "stdio.h"` - Searches the file in Include path + Current dir
- `#include <stdio.h>` - Searches the file in Include path
- Macros - Every template is replaced by its expansion
- Macros have a global effect
- `#define PLANK 6.63E-34` - Simple macro
- `#define AREA(x) PI * x * x` - Macro with argument
- Macros can take multiple arguments - `#define CALC(a, b, c) (a + b * c / 3.14)`
- Macros can be split over multiple lines. Put a `\` at the end of each line, except last line
- Advantage of Macros - Faster than functions
- Advantage of Functions - Occupy less space
- Be aware of side-effects of macros with arguments
- `#define SQUARE(y) y * y`
- would expand `z = SQUARE(3 + 1)` into `z = 3 + 1 * 3 + 1`
- Conditional compilation - Compiles the code only if the condition is true
- Conditional compilation is implemented using `#ifdef`, `#else`, `#endif`, `#ifndef`, `#if`
- Miscellaneous directives :
- `#undef` - undefines a macro that has already been defined
- `#pragma inline` - used for compilation of program that uses assembly language statements
- There are many other `#pragma` directives

## 13 Arrays

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_230_0.png)

> "Bringing order to chaos..."

A variable can hold one value at a time. So, if you have 100 values, how many variables will you need? Well, answer is not 100. It is 1, and that variable is a special variable called Array. This chapter shows you how to work with it...

## Contents

- What are Arrays
  - A Simple Program Using Array
- More on Arrays
  - Array Initialization
  - Array Elements in Memory
  - Bounds Checking
  - Passing Array Elements to a Function
- Pointers and Arrays
  - Accessing Array Elements using Pointers
  - Passing an Array to a Function
- Flexible Arrays
- Programs
- Exercises
- KanNotes

Language provides a capability that enables the programmer to design a set of similar data types, called array. This chapter describes how arrays can be created and manipulated in C. Pointers and arrays are very closely related. This relationship is also discussed in this chapter.

### What are Arrays?

Suppose we wish to arrange the percentage marks obtained by 100 students in ascending order. For this we can either construct 100 variables, each variable containing one student's marks, or construct one variable capable of storing hundred students' marks. Obviously, the second alternative is better as it's easier to handle one variable than handling 100 variables. Such a variable is called an array.

Now a formal definition of an array—an array is a collection of similar elements. These similar elements could be percentage marks of 100 students, or salaries of 300 employees, or ages of 50 employees. What is important is that the elements must be 'similar'. We cannot have an array of 10 numbers, of which 5 are ints and 5 are floats. Usually, the array of characters is called a 'string', whereas an array of ints or floats is called simply an array.

### A Simple Program using Array

Let us write a program to find average marks obtained by a class of 30 students in a test.

```c
#include <stdio.h>
int main()
{
    int avg, sum = 0;
    int i;
    int marks[30]; /* array declaration */
    for (i = 0; i < 29; ++i)
    {
        printf("Enter marks ");
        scanf("%d", &marks[i]); /* store data in array */
    }
    for (i = 0; i < 29; ++i)
        sum = sum + marks[i]; /* read data from an array*/
    avg = sum / 30;
    printf("Average marks = %d\n", avg);
    return 0;
}
```

There is a lot of new material in this program, so let us understand it part by part.

### Array Declaration

Like other variables, an array needs to be declared so that the compiler will know what type of an array and how large an array we want. In our program, we have done this through the statement:

```c
int marks[30];
```

Here, [30] tells the compiler how many elements of the type int will be in our array. This number is often called the ‘dimension’ of the array.

### Accessing Elements of an Array

Once an array is declared, an individual element in it is referred using marks[0], marks[1], marks[2], etc. The number used in [] specifies the element’s position in the array. Array elements are counted starting from 0th element. Thus, marks[2] is not the second element of the array, but the third. 0, 1, 2 are often called subscripts and the array is called a subscripted variable. In our program we have used this form to access array elements in two statements

```c
scanf("%d", &marks[i]);      /* store data in array */
sum = sum + marks[i];          /* read data from an array */
```

In the first statement we are passing the address of marks[i] to scanf() to receive a value in marks[i]. In the second statements we are using marks[i] to get a running sum. Since both these statements are used in a loop, each time through the loop, i takes a different value. So, each time we are scanning or using a new element from the array. This ability to use variables to represent subscripts is what makes arrays so useful. When all the marks have been added up, the result is divided by 30, the number of students, to get the average.

### More on Arrays

Let us now discuss the features which make arrays so convenient to program. We would also learn the possible pitfalls in using them.
