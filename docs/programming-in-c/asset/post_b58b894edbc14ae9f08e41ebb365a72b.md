
## Formatted Output

```
FILE *fopen (const char *filename, const char *mode)
```

Opens the filename in the given mode.

int fprintf (FILE *stream, const char *format ...)
int printf (const char *format ...)
int sprintf (char *s, const char *format)
int fgetc (FILE *stream)
returns the next character of stream as an unsigned char (converted to an int) or EOF if end of file or error occurs.
char *fgets(char *s,int n, FILE *stream)
reads at most the next n-1 characters into the array s. stopping if a newline is encountered: the newline is included in the array, which is terminated by '\0'.
int fputc(int c, FILE *stream)
Writes the character c on stream. It returns the character written, or EOF for error.
int fputs (const char *s,FILE *stream)
writes the string s on stream
int getchar (void)
getchar is equivalent to getc(stdin).
int putchar (int c)
putchar(c) is equivalent to putc (c, stdout)
int puts(const char *s)
writes the string s and a newline to stdout.
int ungetc(int c,FILE *stream)
pushes c back onto stream. Only one character of pushback per stream is guaranteed.
int fscanf (FILE *stream, const char *format ...) - formatted read from file.
int scanf (const char *format ...) - formatted read from console.

## File Positioning Functions

int fseek (FILE *stream, long offset, int origin)
fseek sets the file position for stream;
void rewind (FILE *stream)
moves the file pointer to the first character in the file.

- ERRORS <errno.h>
- EDOM
- errno
- ERANGE

### 8. Common Definitions <stddef.h>

- NULL
- size_t
- wchar_t

### 9. Nonlocal Jumps <setjmp.h>

The header <setjmp.h> defines the macro setjmp and declares one function and one type, for bypassing the normal function call and return.

The type declared is
jmp_buf

which is an array type suitable for holding the information needed to restore a calling environment.

### Example 1

```
#include <setjmp.h>
int setjmp (jmp_buf env);
```

The setjmp macro saves its calling environment in its jmp_buf argument for later use by the longjmp function.

### Example 2

```
#include <setjmp.h>
void longjmp (jmp_buf env, int val);
```

The longjmp function restores the environment saved by the most recent invocation of the setjmp macro in the same invocation of the program, with the corresponding jmp_buf argument.

### 10. Implicit Int

In C90 if a function does not have an explicit return type, it implicitly returns an int. If we do not define function parameters, compiler assumes and declares it as int type. C99 disallows the use of the implicit int.

### 11. Complex Number

C99 standard introduces support for complex numbers and complex arithmetic. C99 defines <complex.h> header file to perform complex arithmetic operation. We can also use the operations !,+-,-,&,&&,==,!= and unary & with complex numbers.

### 12. Comments

C99 allows us to use// comments. Whenever the characters // appear outside quotation marks,
the rest of the line is treated as a comment.

### 13. Declarations

C99 allows mixing declaration and executable code. A variable can be declared anywhere in
a block prior to use. In C99 we can declare variables close to their first use, even if those
declarations appear after executable code in a block. Note that a variable cannot be declared
after code that use the variable.

### 14. Declaring a Variable in For Loop

C99 expands on the C90 definition of the for statement, allowing the initialization clause to
include a declaration within the parenthesis as given below.

```
e.g. for(int i=0; i<9; i++)
{
}
```

### 15. Designated Initializers

This feature is provided in C++11 also. Designated Initializers allows us to initialize the element
of an array, union or struct explicitly by subscript or name.

```
e.g. { int m[5]=
{ [0]=10, // initialize element with designated initializers
[4]=20
};
```

### 16. Type Boolean

C99 provides <stdbool.h> header file to define macros representing the type bool and its value.
These macros replace true with 1, false with 0 and boolean with the C99 keyword _Bool.

### 17. Compiler Minimum Resource Limits

C90 requires implementations of the language to support identifiers of no less than 31 characters
for identifiers with internal linkage (valid only within the file being compiled) and no less
than six characters for identifiers with external linkage (also valid in other files). The C99
standard increases these limits to 63 characters for identifiers with internal linkage and to 31
characters for identifiers with external linkage. These are just lower limits. Compilers are free
to support identifiers with more characters than these limits. Identifiers are now allowed to
contain national language characters. In addition to increasing the identifier length compilers
are required to support, the C99 standard minimum limits on many language features. For
example, compilers are required to support at least 1023 members in a struct, enum or union,
and at least 127 parameters to a function.

## Additional Case Studies

While learning the concepts of the “C” language, a number of programs were executed. In this Annexure, a formal design methodology will be introduced and a set of problems solved. The various steps involved in design of a program are as given below:

- (a) Definition of the problem.
- (b) Analysis of the problem with respect to implementation aspects, i.e., conversion of the problem into a program and redefining the problem, wherever required.
- (c) Development of an algorithm.
- (d) Constructing the program, popularly known as coding or implementation.
- (e) Testing the program.

In simple programs all these steps are carried out as a single activity at one go. Some intelligent persons may jump into coding even before the problem is defined! However, program development should follow these steps to result in satisfaction to the customer. It would also be better to document each one of these activities so that the program development will be systematic. The various steps will be explained with an example so that the concepts will be understood clearly. A program developer should be sure that the program does what is required or intended without any doubt. He should also verify that the program in fact does what was required.

### SUMMATION OF A SET OF NUMBERS

### Problem Definition

The starting point of program development is the need to define a problem at hand. It could be the preparation of a grade sheet in a school, preparing a pay bill in an office, management of inventory in a manufacturing organization, issue of books in a library etc. Each one is a real life problem and is not as simple as solving a simple mathematical equation. The problem is given by the user of the program to the developer. The developer may form his own opinion about the problem at hand and develop the program. However, this is not the correct way to go about program development, since the user will have difficulties in usage of the program after development. The objective is to satisfy the user so that the program helps him to improve the productivity and quality of the operation. Therefore the user must decide what he wants. The user knows what he wants, but does not know how to express himself. Therefore the programmer has to discuss the problem in detail with the user, so that the program meets all the requirements of the user in totality. The agreed requirements should be documented properly. The developer should therefore not make his own assumptions about the actual requirement and go ahead with the development.

Now we are to write a program for the summation of a set of numbers. This is the problem definition, and must be understood clearly.

### Analysis of Requirement

The defined problem cannot be implemented straightaway. Although a very simple problem is given, a number of questions are to be answered before its implementation. Therefore the requirement has to be analyzed and the questions are to be noted down before discussion with the user. The following questions arise with reference to the problem:

- 1. Are the numbers stored as part of the program?
- 2. Are they to be received at run time?
- 3. If so, how many numbers?
- 4. What is the data type of the numbers?
- 5. In what form the result is to be displayed?
- 6. Should the result also give the numbers in addition to the sum?

A meeting was arranged with the user. All these questions were posed. The user gave a one-line reply as follows:

> "I want to add any type of whole numbers. I will know how many numbers, only at the time of executing the program."

He does not have the time to give more information. But he has given some information anyway, as given below:

- (a) He wants to have the flexibility of giving any amount of numbers, sometimes 10, and sometimes 6.
- (b) He wants to enter the numbers at run time.
- (c) He is not sure about the data type, except that they are whole numbers.
- (d) He is only interested in printing the sum.

With these inputs the requirement definition was modified as given below:

The program will be given integers at run time. The total number of integers will also be given at run time. The program should print the sum of the integers.

The revised definition was shown to the user who readily agreed and confirmed that it matched his requirements.

Thus the problem given should be analyzed with implementation in mind. Specific queries are to be formulated to find answers from the user and should be documented. The user should be approached with these questions. After discussions the problem should be redefined and the approval of the user should be taken for the revised requirements definition.
