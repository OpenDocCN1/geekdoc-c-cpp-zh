
## Function main

Every C program needs a function main to do anything. It signifies the beginning of the program. Most simple C programs consist of only one function: main. There are more general rules for functions, but the function main always begins as follows:

```
int main() {

```

The first word, int, refers to the function's return type. The name of the function follows its return type after a space. The two parentheses indicate that main is a function, as opposed to a variable. Finally, the open squiggly brace indicates the beginning of function main. It is also acceptable to place this squiggly brace in the very first column of the next line:

```
int main() {

```

## Function printf

The function printf is defined in the stdio.h library. It allows you to print out information to the screen. In its most simple use, you type printf followed by parentheses. Inside the parentheses, you place what is known as a string literal. A string literal is a sequence of characters denoted by a beginning and ending double quote. Whatever is inside these quotes will get printed exactly, except for a few exceptions. Here is the line from our program:

```
printf("I love C programming!!!\n");
```

The only characters that seem a bit bizarre between the double quotes are the backslash and the n that follows it. In fact, these two characters together represent the code for a special character called the newline character. The job of the newline character is to advance the cursor, which indicates where future prints will occur, to the next line, left-justified. Thus, if we follow this statement with another printf, the contents of that second printf will appear below the line

```
I love C programming!!!
```

instead of to the right of it.

## Return values

Functions sometimes return values. Since function main indicates it will return an int, the function must return some integer. For right now, just always copy the line

```
return 0;
```

at the end of function main. Essentially, this indicates that the program has completed successfully. Right after this line, we have a close squiggly brace to indicate the end of main. This also signifies the end of the program.

## What to automatically “copy” for now

Generally speaking, the following parts of the program above will be part of all your future programs, so it’s a good idea, for now, before the reasoning for all of this is perfectly clear, to simply memorize these pieces (or at least be able to look these lines up), for future programs:

```
// Header Comment

#include <stdio.h>

int main() {
    // Put substantive part of your program here.

    return 0;
}
```

## Basic Components of C

### 6.1 Variables

#### Data Types

As mentioned in the introduction, the most complicated computer programs simply store data, make simple arithmetic and logical calculations with that data, and then change the value of the data stored. Unlike humans however, a computer must store data in a standard, unambiguous manner. Primitive data types native to the C language aid this standardization. In particular, in order to store data in a C computer program, you must store it in one of the primitive data types given by C. Of these data types, the most common ones you will use are:

int, char, float, double

A type specifies what kind of information will be stored.

For example, an int stores an integer in between -2^31 and 2^31 - 1. Typically, most applications don't compute integers outside of this range, so this type will suffice for our purposes. However, it must be noted that for computations with very large integers of more than 10 digits, an int can not store the data accurately:

A char stores a single character. A character includes any key on the keyboard, along with a few 'special' characters that are not necessarily printable. All characters are stored inside the computer as integers in between 0 and 255. The numeric value of a character is known as its ASCII value. We'll talk more about these later. Strings, which we will often use, technically are not primitive data types, but are rather several char variables strung together.

The types float and double store decimal numbers to varying precision. Specifically, each of these stores a number in scientific notation, storing a mantissa and exponent. Thus, floats and doubles can store very large or very small values, but only accurate to a few decimal places. In particular, floats store decimal numbers to about 6 digits of precision, while doubles store decimal numbers to about 13 digits of precision.

#### How to use a variable in a program

In order to use a variable in a program, you must first declare the variable. You should only declare a variable once in a program, even though you can use it many times. Here is an example of a variable declaration:

```
int feet_in_mile;
```

After this line is executed, the computer allocates space for an integer variable. The name given to that space is `feet_in_mile`. This is known as the variable's identifier.

In our example, the effect of the statement can be visually represented as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_146_0.png)

This picture is a model of what is going on inside the computer after the line of code above is executed. The ability to follow a computer program line-by-line, also known as tracing, is a critical ability for a programmer. Keeping a visual representation/model of what is going on inside the computer greatly aids programmers with tracing. Throughout this book, pictures like this will be used to illustrate what is going on (approximately) inside the computer's memory, as each step is executed.

Based on this line of code, the variable (the box) may store any value. We can initialize the variable on the following line as follows:

```
feet_in_mile = 0;
```

This tells the computer to take the value on the right of the = and store it in the variable to the left of the =. This statement is an example of an assignment statement, which will be discussed in greater detail shortly. Just as the print statement, an assignment statement is terminated with a semicolon.

The picture after this statement is as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_146_1.png)

Once you declare it, typically, you should initialize the value of the variable. These two components have been separated into two steps to illustrate what accomplishes each part, but these two things can be done in one step as follows:

```
int feet_in_mile = 0;
```

Once a variable has a value, it can be used in statements for computational purposes. After we examine the rules for valid identifiers, the assignment statement and how to print out the value of a variable, we'll be ready to look at a second sample program.

#### Rules for Valid Identifiers

The rules for valid identifiers, the names you can assign to variables, are as follows:

- 1) Must be comprised of letters, digits and/or underscores.
- 2) A letter or underscore must be the first character.
- 3) Identifiers ARE case sensitive. Thus, the identifier RATE is different than the identifier rate.
- 4) Must not be a keyword. A keyword is a word reserved in the C language with special meaning. Here are some examples of keywords: char, int, float, return, and switch. Here is a complete list of keywords in C:

| auto | do | goto | return | typedef | _Complex* |
|------|----|------|--------|---------|-----------|
| break | double | if | short | union | _Imaginary* |
| case | else | inline* | signed | unsigned | |
| char | enum | int | sizeof | void | |
| const | extern | long | static | volatile | |
| continue | float | register | struct | while | |
| default | for | restrict* | switch | _Bool* | |

The * denotes that these were added keywords in C99. The rest were also keywords in the previous version of C. (Note: This list was taken from page 26 of C Programming: A Modern Approach, Second Edition by K. N. King. Also, the older keywords can be verified at this link:

http://www.itee.uq.edu.au/~comp2303/Lecs_C_ref/C/SYNTAX/keywords.html)

- 5) Although this isn't a rule, a good programming practice is to choose variable names that specify the function of the variable.

### 6.2 Assignment Statement

#### Syntax

By definition, a variable must have the ability to change. One of the ways in which a variable can change value within a C program is through the assignment statement. Here is an example of a couple variable declarations followed by an assignment statement:

```
int dimes = 8;
int nickels = 6;
int totalcents;
totalcents = 10*dimes + 5*nickels; // Assignment statement
```

The general syntax of an assignment statement is as follows:

```
<var> = <expression>;
```

The type of the variable on the left and the expression on the right must be compatible. In the example above, the type of both is int. Expressions range in complexity from a single number, such as 0, to being arbitrarily complex with many variables, constants and arithmetic expressions, such as b*b - 4*a*c.
