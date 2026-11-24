
## PROGRAMMING IN C

A Step-by-Step Guide to Programming in C Master the Fundamentals and Unlock Your Coding Potential Today.

FOR BTECH/BCA/MCA/BSC.IT & DIPLOMA STUDENTS

![](img/c7b2cbb2f955507c006f5e692cf7124e_0_0.png)

## Unit 1 Introduction to C Programming

### Structure:

- 1.1 Introduction
- Objectives
- 1.2 Features of C and its Basic Structure
- 1.3 Simple C programs
- 1.4 Constants
- Integer Constants
- Real Constants
- Character Constants
- String Constants
- Backslash Character Constants
- 1.5 Concept of an Integer and Variable
- 1.6 Rules for naming Variables and assigning values to variables
- 1.7 Summary
- 1.8 Terminal Questions
- 1.9 Answers to Self Assessment Questions
- 1.10 Answers to Terminal Questions
- 1.11 Exercises

### 1.1 Introduction

C is a general-purpose, structured programming language. Its instructions consist of terms that resemble algebraic expressions, augmented by certain English keywords such as if, else, for, do and while. C was the offspring of the ‘Basic Combined Programming Language’ (BCPL) called B, developed in the 1960’s at Cambridge University. B language was modified by Dennis Ritchie and was implemented at Bell laboratories in 1972. The new language was named C. Since it was developed along with the UNIX operating system, it is strongly associated with UNIX. This operating system, which was also developed at Bell laboratories, was coded almost entirely in C.

In C, the type of a variable determines what kinds of values it may take on. The type of an object determines the set of values it can have and what operations can be performed on it. This is a fairly formal, mathematical definition of what a type is, but it is traditional (and meaningful). There are several implications to remember:

- 1. The “set of values” is finite. C’s int type cannot represent all of the integers; its float type cannot represent all floating-point numbers.
- 2. When you’re using an object (that is, a variable) of some type, you may have to remember what values it can take on and what operations you can perform on it. For example, there are several operators which play with the binary (bit-level) representation of integers, but these operators are not meaningful for and may not be applied to floating-point operands.
- 3. When declaring a new variable and picking a type for it, you have to keep in mind the values and operations you’ll be needing.

This unit will introduce you to C programming with its various features, structure and how the C programs are constructed with simple examples.

### Objectives:
After studying this unit, you should be able to:

- discuss the features of C programming language
- explain the basic structure of a C program
- write simple programs in C
- construct and use the concept of Constants and Integers
- use the variable and its declaration in C

### 1.2 Features of C and its Basic Structure

C is characterized by the ability to write very concise source programs, due in part to the large number of operators included within the language.

It has a relatively small instruction set, though actual implementations include extensive library functions which enhance the basic instructions. The language encourages users to write additional library functions of their own. Thus, the features and capabilities of the language can easily be extended by the user.

C compilers are commonly available for computers of all sizes. The compilers are usually compact, and they generate object programs that are small and highly efficient when compared with programs compiled from other high-level languages.

Another important characteristic of C is that its programs are highly portable, even more so than with other high-level languages. The reason for this is that C relegates most computer dependent features to its library functions. Thus, every version of C is accompanied by its own set of library functions, which are written for the particular characteristics of the host computer.

A C program can be viewed as a group of building blocks called functions. A function is a subroutine that may include one or more statements designed to perform a specific task. To write a C program we first create functions and then put them together. A C program may contain one or more sections shown in Fig. 1.1.

The documentation section consists of a set of comment (remarks) lines giving the name of the program, the author and other details which the programmer would like to use later. Comments may appear anywhere within a program, as long as they are placed within the delimiters /* and */ (e.g., /*this is a comment*/). Such comments are helpful in identifying the program's principal features or in explaining the underlying logic of various program features.

- Documentation section
- Link section
- Definition section
- Global declaration section
- main() function section {
- Declaration part
- Executable part
- }
- Subprogram section
- Function 1
- Function 2
- .
- .
- Function n

### Figure 1.1: Sections in a C program

The link section provides instructions to the compiler to link functions from the system library. The definition section defines all symbolic constants.

There are some variables that are used in more than one function. Such variables are called *global* variables and are declared in the global declaration section that is outside of all the functions.

Every C program must have one **main** function section. This section contains two parts, declaration part and executable part. The declaration part declares all the variables used in the executable part. There is at least one statement in the executable part. These two parts must appear between opening and closing braces ({ and }). The program execution begins at the opening brace and ends at the closing brace. The closing brace of the main function section is the logical end of the program. All statements in the declaration and executable parts end with a semicolon(;).

The subprogram section contains all the user-defined functions that are called in the **main** function. User-defined functions are generally placed immediately after the **main** function, although they may appear in any order.

All sections, except the **main** function section may be absent when they are not required.

### Self Assessment Questions

- 1. Using C language programmers can write their own library functions.
- (True/False)
- 2. C is a ______ level programming language.
- 3. The documentation section contains a set of ______ lines.
- 4. Every C program must have one **main**() function. (True/False)

### 1.3 Simple C Programs

Let us see a simple c program given below: #include <stdio.h>

```
main()
{
printf("Hello, world!\n");
return 0;
}
```

If you have a C compiler, the first thing to do is figure out how to type this program in and compile it and run it and see where its output went.

The first line is practically boilerplate; it will appear in almost all programs we write. It asks that some definitions having to do with the “Standard I/O Library” be included in our program; these definitions are needed if we are to call the library function printf correctly.

The second line says that we are defining a function named main. Most of the time, we can name our functions anything we want, but the function name main is special: it is the function that will be “called” first when our program starts running. The empty pair of parentheses indicates that our main function accepts no arguments, that is, there isn’t any information which needs to be passed in when the function is called.

The braces { and } surround a list of statements in C. Here, they surround the list of statements making up the function main.

The line
printf("Hello, world!\n");
is the first statement in the program. It asks that the function printf be called; printf is a library function which prints formatted output. The parentheses surround **printf**'s argument list: the information which is handed to it which it should act on. The semicolon at the end of the line terminates the statement.

**printf**'s first (and, in this case, only) argument is the string which it should print. The string, enclosed in double quotes (""), consists of the words “Hello, world!” followed by a special sequence: \n. In strings, any two-character sequence beginning with the backslash `\` represents a single special character. The sequence \n represents the “ ‘new line” character, which prints a carriage return or line feed or whatever it takes to end one line of output and move down to the next. (This program only prints one line of output, but it’s still important to terminate it.)

The second line in the **main** function is
**return 0;**

In general, a function may return a value to its caller, and **main** is no exception. When **main** returns (that is, reaches its end and stops functioning), the program is at its end, and the return value from **main** tells the operating system (or whatever invoked the program that **main** is the main function of) whether it succeeded or not. By convention, a return value of 0 indicates success.

### Program 1.1: Area of a circle

Here is an elementary C program that reads in the radius of a circle, calculates the area and then writes the calculated result.

```
#include <stdio.h> /* Library file access */
/* program to calculate the area of a circle */ /* Title (Comment) */ main() /* Function heading */
{
float radius, area; /*Variable declarations */
printf("Radius=?"); /* Output statement(prompt) */
```
