# # Comments

Lines 1 and 2

```
// Fig. 2.1: fig02_01.cpp
// Text-printing program.
```

each begin with //, indicating that the remainder of each line is a comment. You insert comments to document your programs and to help other people read and understand them. Comments do not cause the computer to perform any action when the program is run—they're ignored by the C++ compiler and do not cause any machine-language object code to be generated. The comment Text-printing program describes the purpose of the program. A comment beginning with // is called a single-line comment because it terminates at the end of the current line. (Note: You also may use comments containing one or more lines enclosed in /* and */.)

> **Good Programming Practice 2.1**
> Every program should begin with a comment that describes the purpose of the program.

# ## #include Preprocessing Directive

Line 3

```
#include <iostream> // allows program to output data to the screen
```

is a preprocessing directive, which is a message to the C++ preprocessor (introduced in Section 1.9). Lines that begin with # are processed by the preprocessor before the program is compiled. This line notifies the preprocessor to include in the program the contents of the input/output stream header <iostream>. This header is a file containing information used by the compiler when compiling any program that outputs data to the screen or inputs data from the keyboard using C++'s stream input/output. The program in Fig. 2.1 outputs data to the screen, as well soon see. We discuss headers in more detail in Chapter 6 and explain the contents of <iostream> in Chapter 13.

> **Common Programming Error 2.1**
> Forgetting to include the <iostream> header in a program that inputs data from the keyboard or outputs data to the screen causes the compiler to issue an error message.

# ## Blank Lines and White Space

Line 4

Line 4 is simply a blank line. You use blank lines, space characters and tab characters (i.e., “tabs”) to make programs easier to read. Together, these characters are known as white space. White-space characters are normally ignored by the compiler.

# ## The main Function

Line 5

```
// function main begins program execution
```

is another single-line comment indicating that program execution begins at the next line.

Line 6

```
int main()
```