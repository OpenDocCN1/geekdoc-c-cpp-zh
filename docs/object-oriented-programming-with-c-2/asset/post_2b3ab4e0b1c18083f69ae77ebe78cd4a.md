
## Chapter 12
The C++ Preprocessor

### 12.1 Introduction

The preprocessor is another distinctive feature of C++ (and C). In other higher level languages, the source program is submitted directly to the corresponding language compiler, which in turn produces object code. But in C++, the source program is first passed to the program called preprocessor, the preprocessor acts on the source program according to the instructions specified to it in the source program and the output produced by the preprocessor is then submitted to C++ compiler. The instructions specified in the source program to the preprocessor are called the preprocessor directives. The preprocessor plays a very important role in enhancing the readability, modifiability, and portability of the C++ programs.

Source-program ---> Preprocessor ---> Expanded source program ---> C++ compiler

Following are the general rules governing the preprocessor directives:

- 1. All preprocessor directives should start with the symbol #. ANSI allows the symbol to be preceded by spaces or tabs.
- 2. Only one directive can appear in a line.
- 3. The directives are not terminated by semicolons.
- 4. The preprocessor directives can be placed anywhere in a source program. The directives apply to the source code, which follows them.

The preprocessor directives are broadly classified into three types based on the purposes for which they are used.

- 1. Files Inclusion Directives
- 2. Macros Definition Directives
- 3. Conditional Compilation Directives.

### 12.2 Files Inclusion Directive [#include]

The #include preprocessor directive has already been used in all our programs and we know that it is used to include a file as part of the source program file. For example, in response to the directive #include <stdio.h>, the preprocessor expands the source file by embedding the contents of the header file stdio.h, before the source program is submitted to the C++ compiler. In all our earlier programs, #include has been used to include the header files. As a matter of fact, contents of any text file can be included as part of a source program with the help of the directive. If the file name is enclosed within double quotes then the file is expected to be available in the current working directory. Suppose a file by name functions.c in the current working directory, contains the definitions for the functions used by a program, the file functions.c can be included as part of the source program with the directive #include “functions.c”.

```
#include <iostream.h>
#include "functions.c"
int main(void)
{
	return 0;
}
```

Here, the preprocessor embeds the contents of the header file stdio.h and contents of the file functions.c into the source program before the program is passed onto the compiler.

### 12.3 Macros Definition Directives [#define, #undef]

A macro is defined to be a symbolic name assigned to a segment of text. The preprocessor directive #define is used for defining macros. The syntax of its usage is as follows:

```
#define MACRO_NAME segment_of_text
```

Here, MACRO_NAME is the name of a macro; it should conform to the rules, which are used to construct valid identifiers and normally it is written using upper case letters just to distinguish it from the identifiers. segment_of_text is actually the string referred to by the MACRO_NAME. Once a symbolic name (MACRO_NAME) is assigned to a segment of text, throughout the program, the symbolic name can be used in place of the segment of text. The preprocessor then replaces all the occurrences of the MACRO_NAME by the segment of text.

### EXAMPLES

- 1. #define COUNT 10

COUNT becomes the symbolic name for the constant 10.

- 2. #define NO_OF_STUDENTS 100

NO_OF_STUDENTS becomes the symbolic name for the constant 100.

### Program 12.1 To Illustrate Macros Definition

```
#define PI 3.14
#include <iostream.h>
int main(void)
{
    int r;
    float area, circum;
    cout << "Enter radius of a circle \n";
    cin >> r;
    area = PI * r * r;
    circum = 2 * PI * r;
    cout << "Area = " << area << "\n";
    cout << "Circumference = " << circum << "\n";
    return 0;
}
```

The preprocessor acts on the source program and produces the following output. Note that the macro PI has been replaced by the value 3.14 by the preprocessor. The process of replacement of macros by their corresponding segments of text is termed as macros substitution. The output produced by the preprocessor is then submitted to the compiler for compilation.

```
#define PI 3.14
#include <iostream.h>
int main(void)
{
    int r;
    float area, circum;
    cout << "Enter radius of a circle \n";
    cin >> r;
    area = 3.14 * r * r;
    circum = 2 * 3.14 * r;
    cout << " Area = " << area << "\n";
    cout << "Circumference = " << circum << "\n";
    return 0;
}
```

Input-Output:

Enter radius of a circle
4
Area = 50.240002
Circumference = 25.120001

In Program 12.1, the segment of text happened to be a numeric value. In fact, it can be a string enclosed within double quotes or a C++ statement.

### EXAMPLE

```
#define ACCEPT cout << "Enter two numbers \n"
```

Here, the macro ACCEPT is assigned a C++ statement cout << "Enter two numbers \n".

### Program 12.2 To Illustrate a Macro Definition

```
#define ACCEPT cout << "Enter two numbers \n"
#include <iostream.h>

int main(void)
{
    int a, b;

    ACCEPT;

    /* Expanded to cout << "Enter two numbers \n" by the preprocessor */
    cin >> a >> b;
    cout << "a = " << a << "b = " << b << "\n";
    return 0;
}
```

Input-Output:

Enter two numbers
4 5
a = 4 b = 5

Note: We can use const qualifier also to define constants.

### 12.3.1 Macros with Arguments

The preprocessor permits us to pass arguments to macros in much the same way as we pass arguments to functions. Let us now explore the possibility of passing arguments to macros and understand how macros with arguments are helpful.

Consider the following C++ statement:

```
if ( a > 0) a = a + 1
```

If we are to assign a symbolic name for this, we would define a macro INCREMENT_A as follows:

```
#define INCREMENT_A if ( a > 0) a = a + 1
```

Consider another C++ conditional statement:

```
if ( b > 0) b = b + 1
```

If we are to assign a symbolic name for the statement, we can define another macro INCREMENT_B as follows:

```
#define INCREMENT_B if ( b > 0) b = b + 1
```

As can be seen, both the statements have the same structure except the variable names. Here, we can define only one macro by name INCREMENT with an argument and it can represent both the conditional statements considered earlier. The macro is defined as follows:

```
#define INCREMENT(x) if ( x > 0 ) x = x + 1
```

Now,
INCREMENT (a) would be expanded to the statement if ( a > 0 ) a = a + 1
INCREMENT (b) would be expanded to the statement if ( b > 0 ) b = b + 1
INCREMENT (c) would be expanded to the statement if ( c > 0 ) c = c + 1
and so on.

### Program 12.3 To Illustrate a Macro with Arguments

```
#include <iostream.h>
#define INCREMENT(x) if (x > 0) x = x + 1

int main(void)
{
 int a, b;

 cout << "Enter the value of a \n";
 cin >> a;
 cout << " Given value of a = " << a << "\n";
 INCREMENT(a); /* would expand to if ( a > 0) a = a + 1 */
 cout << "New Value of a = " << a << "\n";

 cout << "Enter the value of b \n";
 cin >> b;
 cout << "Given value of b = " << b << "\n";
 INCREMENT(b); /* would expand to if ( b > 0) b = b + 1 */
 cout << "New Value of b = " << b << "\n";

 return 0;
}
```

Input-Output:

Enter the value of a
4
Given value of a = 4
New Value of a = 5

Enter the value of b
6
Given value of b = 6
New Value of b = 7

Consider the preprocessor directive #define SQUARE(x) x * x. The macro SQUARE (x) is to find the square of the argument x. Now, the macro SQUARE (3) expands to 3 * 3. We would get the square of 3, which is 9. To find the square of the expression a + 2, we would use the macro SQUARE (a + 2). The macro SQUARE (a + 2) expands to a + 2 * a + 2, the value of the expression will not be the square
