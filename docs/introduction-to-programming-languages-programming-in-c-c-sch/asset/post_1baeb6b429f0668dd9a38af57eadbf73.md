

```c
printf("Please enter the dog's info in the following format:\n");
printf("name:breed:owner\n");
fgets(tempstr, sizeof(tempstr), stdin); // read from keyboard
// change '\n' char attached to tempstr into null terminator
tempstr[strlen(tempstr) - 1] = '\0';
char* name = strtok(tempstr, ":"); // parse to ":"
char* breed = strtok(NULL, ":"); // remove separator
char* owner = strtok(NULL, ":"); // remove separator
```

where strtok function is used to parse the string and extract the part of the string separated by a separator. In this example, ":" is used. You can use other separators, such as " " or "\n". In the program, function call strtok(tempstr, ":"); will read tempstr up to ":", while strtok(NULL, ":"); will remove ":" and return the remaining string.

### 2.1.3 Formatted input and output functions

The basic input/output functions allow us to read and write a character at a time. They cannot be used to read and write other types of variables and cannot control the format of output.

The formatted input/output functions are printf and scanf that take an argument for formatting information. The following program demonstrates a simple use of the functions.

```c
/* The program takes a number from the keyboard, processes the number,
and then prints the result. */
#include <stdio.h>
main ()
{
    int i; // i is an integer type variable
    float n = 5.0; // n is floating-point type and is initialized to 5.0
    printf("Please enter an integer\n");
    scanf("%d", &i); // An integer is expected from the keyboard
    if (i > n)
        n = n + i;
    else
        n = n - i;
    printf("i = %d\t n = %f\n", i, n); // %d, \t, %f, and \n control formats
}
```

Assume a number 12 is entered when scanf is executed; the output of the program is

i = 12 n = 17.0

Generally, the formats of scanf and printf are

```c
scanf ("control sequence", &variable1, &variable2, ... &variablek);
printf ("control sequence", expressions);
```

In the scanf function, the ampersand "&" is the address of operator that returns the address of the variable. Using the address-of operator in the argument of a function (e.g., &i in scanf) enforces the parameter passing by reference. Parameter-passing mechanisms will be explained in detail later in Section 2.6.

In the `printf` function, the “expressions” is a list of expressions whose values are to be printed out. Each expression is separated by a comma.

The control sequence includes constant strings to be printed (e.g., “i = ”), and control symbols to be used to convert the input/output from their numeric values that are stored in the computer to their character format displayed. The control symbol “%d” in the `scanf` and `printf` signifies that the next argument in the argument list is to be interpreted as a decimal number and “%f” signifies that the next argument is to be interpreted as a Floating-point number. The other control characters include “%c” for characters and “%s” for strings of characters. The symbols “\n” and “\t” signify the “newline” that puts the next output on a new line, and “\tab” puts the next output after a tab. If there is no “newline” or “\tab” at the end of the first output line, successive calls to `printf` (or `putchar`) will simply append the string or character to the previous output line.

In C++, a different library package and different I/O functions are used. When you use C++ specific features, your program name must have an extension .cpp for C++ program. If you use extension .c, your program will be considered to be a C program only, and you will obtain compilation errors for C++ specific features.

```cpp
#include <iostream> // iostream is the C++ library I/O package
using namespace std;
void main() {
    int i, j, sum; // declaration
    cout << "Enter an integer" << endl; // prompt for input
    cin >> i; // read an integer and put in variable i
    cout << "Enter an integer" << endl;
    cin >> j; // read an integer and put in variable j
    sum = i + j;
    cout << "Sum is " << sum << endl; // print sum
}
```

A scenario of execution of the program is

```
Enter an integer
5
Enter an integer
7
Sum is 12
```

In the program, the functions `cin` and `cout` are C++ standard input and output functions. The function `endl` is the C++ `newline` function corresponding to C’s “\n”.

In C-formatted I/O, a programmer must specify the type of variables to be printed. In C++, the types are automatically recognized. This improvement simplifies printing statements in most cases. Unfortunately, we still have situations where we have to tell the program what type of data to print. For example, a character type in C/C++ is the same as an integer type. How do we tell the program that we want to print a character or an integer? The solution is type casting. The following example shows how a character type variable c, initialized to 68 and corresponding to the ASCII character “D”, is printed as integer 68 and as character “D” using `printf` and `std::cout`, respectively. The ASCII table is given in Appendix C.

```cpp
#include <iostream>
using namespace std;

void main(void) {
   char c = 68;
   printf("%c = %d", c);
   printf("\tc = %c\n", c);
   cout << "c = " << (int) c;
   cout << "\t" << c << endl;
}
```

The output of the program is

```
c = 68 c = D
c = 68 c = D
```

Please note that C++ I/O package <iostream> contains all C-styled I/O functions and control symbols like printf, scanf, "\n" and "\t."

## 2.2 Control structures in C/C++

In this section, we briefly review the basic control structures in C/C++, which are similar in all imperative programming languages. The topics we will discuss are

- operators and the order of evaluation,
- basic selection structures,
- multiple selection structures, and
- iteration structures.

Recursion structures are much more complex and will be discussed in Section 2.7 in detail. Chapters 4 and 5 will have even more discussion on this topic.

### 2.2.1 Operators and the order of evaluation

C/C++ provides a set of operators to allow programmers to write complex arithmetic and logical expressions. The precedence and associativity of C/C++ operators affect the grouping and evaluation of operands in expressions. Table 2.1 summarizes the precedence and associativity (the order in which the operands are evaluated) of C operators, listing them in the order of precedence from highest to lowest. Operators with higher precedence are evaluated first. If two operators have equal precedence (they appear at the same level in the table), they are evaluated according to their associativity, either from right to left or from left to right, as defined in the right column of the table.

Table B.4 in Appendix B gives a complete list of the C/C++ operators, their precedence, description, and associativity.

Please note that C/C++ use a lazy evaluation policy; that is, an expression will be evaluated only if its value is needed. For example, if we have an expression

```
(i == 0) && j++
```

the second operand, j++, will be evaluated only if i == 0 is true (nonzero). Thus, j will not be incremented if i == 0 is false (0).

| Operators | Type of operation | Associativity |
|---|---|---|
| [ ] ( ) . -> postfix ++ and postfix -- | Expression | Left to right |
| prefix ++ and prefix -- sizeof & * + - ! | Unary | Right to left |
| Typecasts | Unary | Right to left |
| * / % | Multiplicative | Left to right |
| + - | Additive | Left to right |
| << >> | Bitwise shift | Left to right |
| <= >= > | Relational | Left to right |
| == != | Equality | Left to right |
| & | Bitwise-AND | Left to right |
| ^ | Bitwise-exclusive-OR | Left to right |
| \| | Bitwise-inclusive-OR | Left to right |
| && | Logical-AND | Left to right |
| \|\| | Logical-OR | Left to right |
| ? : | Conditional-expression | Right to left |
| = *= /= %= += -= <<= >>= &= ^= |= | Assignment | Right to left |
| , | Sequential evaluation | Left to right |

Table 2.1. C/C++ operators and their precedence.

### 2.2.2 Basic selection structures (if-then-else and the conditional expression)

The basic selection structure in C/C++ is implemented by if-then and if-then-else statements, which can be defined by the syntax graph in Figure 2.1.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_58_0.png)

Figure 2.1. Syntax graph for if-then-else in C/C++.

In the syntax graph, <block1> and <block2> contain zero, one, or a block of statements. A block of statements are enclosed within curly braces, which can contain zero, one, or multiple statements. Local declaration can be given in each block. The <condition> is any expression that evaluates to integer value. If the expression evaluates to 0 (considered "false"), <block2> will be executed, otherwise (any nonzero value will be considered "true"), <block1> will be executed. In the syntax graph, we omitted the arrow before the keyword if. In C, there is no Boolean type, while in C++ a Boolean type is predefined.

The following example illustrates the use of conditional structure and logic and relational operators.

```c
if (a == b && c <= d)
    x = 0;
else {
    x = 1;
    y = 2;
}
```

