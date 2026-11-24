
- J Juliet
- K Kilo
- L Lima
- M Mike
- N November
- O Oscar
- P Papa
- Q Quebec
- R Romeo
- S Sierra
- T Tango
- U Uniform
- V Victor
- W Whiskey
- X X-ray
- Y Yankee
- Z Zulu

Be sure to use proper formatting and appropriate comments in your code. Provide appropriate prompts to the user. The output should be labeled clearly and formatted neatly.

11. You've been asked to write a program to grade a multiple-choice exam. The exam has 20 questions, each answered with a letter in the range of 'a' through 'f'. The data are stored on a file (exams.dat) where the first line is the key, consisting of a string of 20 characters. The remaining lines on the file are exam answers; each consists of a student ID number, a space, and a string of 20 characters. The program should read the key, read each exam, and output the ID number and score to file scores.dat. Erroneous input should result in an error message. For example, given the data

```
abcdefabcdefabcdefab
1234567 abcdefabcdefabcdefab
9876543 abcdefbbdfebcbcdefac
5554446 abcdefabcdefabcdef
4445556 abcdefabcdefabcdefabcd
3332221 abcdefghijklmnopqrst
```

the program would output the following data on scores.dat:

```
1234567 20
9876543 15
5554446 Too few answers
4445556 Too many answers
3332221 Invalid answers
```

Use functional decomposition to solve the problem and code the solution using functions as appropriate. Be sure to use proper formatting and appropriate comments in your code. The output should be formatted neatly, and the error messages should be informative.

## Case Study Follow-Up

- 1. Test the LawnCare application using a file with no data. What happens? If this input causes an error, rewrite the program to handle this situation.
- 2. Test the LawnCare application using a file with only one customer. What happens? If this input causes an error, rewrite the program to handle this situation.
- 3. The current version writes a bill with a zero amount due if there are no jobs. Rewrite the application so that no bill is written if there are no jobs.

## Scope, Lifetime, and More on Functions

- To know what a global reference is.
- To understand and be able to avoid unwanted side effects.
- To know when to use a value-returning function.

*To be able to:*
- Determine which variables in a program are local.
- Determine which variables are accessible in a given block.
- Determine the lifetime of each variable in a program.
- Design and code a value-returning function for a specified task.
- Invoke a value-returning function properly.

![](img/2f70687b46b1c97cd2f65c31b526af4b_433_0.png)

As programs get larger and more complicated, the number of identifiers in a program increases. We invent function names, variable names, constant identifiers, and so on. Some of these identifiers we declare inside blocks. Other identifiers—function names, for example—we declare outside of any block. This chapter examines the C++ rules by which a function may access identifiers that are declared outside its own block. Using these rules, we return to the discussion of interface design that we began in Chapter 8.

Finally, we look at the second kind of subprogram provided by C++: the value-returning function. Unlike void functions, which return results (if any) through the parameter list, a value-returning function returns a single result—the function value—to the expression from which it was called. In this chapter, you learn how to write user-defined value-returning functions.

### 9.1 Scope of Identifiers

As we saw in Chapter 8, local variables are those declared inside a block, such as the body of a function. Recall that local variables cannot be accessed outside the block that contains them. The same access rule applies to declarations of named constants: Local constants may be accessed only in the block in which they are declared.

Any block—not just a function body—can contain variable and constant declarations. For example, this if statement contains a block that declares a local variable n:

```cpp
if (alpha > 3)
{
    int n;             // n is defined here
    cin >> n;
    beta = beta + n;
}                      // n becomes undefined here
```

Like any other local variable, n cannot be accessed by any statement outside the block containing its declaration. It is defined for all statements that follow it within its block, and it is undefined outside of the block.

Scope The region of program code where it is legal to reference (see an identifier).

If we listed all the places from which an identifier could be accessed legally, we would describe that identifier's scope of visibility or scope of access, often just called its scope.

C++ defines several categories of scope for any identifier. We begin by describing three of these categories.

- 1. Class scope. This term refers to the data type called a class, which we mentioned briefly in Chapter 4. We will postpone our detailed discussion of class scope until Chapter 12.

- 2. Local scope. The scope of an identifier declared inside a block extends from the point of declaration to the end of that block. Also, the scope of a function parameter extends from where it is declared in the heading to the end of the function body. You can think of a function parameter's scope as being the same as if it was a local variable declared before anything else in function body.

- 3. Global scope. The scope of an identifier declared outside all functions and classes extends from the point of declaration to the end of the entire file containing the program code.

C++ function names have global scope. (We discuss an exception to this rule in Chapter 12.) Once a function name has been declared, it can be invoked by any other function in the rest of the program. In C++, there is no such thing as a local function—that is, you cannot nest a function definition inside another function definition.

Global variables and constants are those declared outside all functions. In the following code fragment, gamma is a global variable and can be accessed directly by statements in main and SomeFunc:

```cpp
int gamma;      // Global variable

int main()
{
    gamma = 3;
    .
    .
    .
}

void SomeFunc()
{
    gamma = 5;
    .
    .
    .
}
```

> Name precedence The precedence that a local identifier in a function has over a global identifier with the same name in any references that the function makes to that identifier; also called name hiding.

When a function declares a local identifier with the same name as a global identifier, the local identifier takes precedence within the function.

This principle is called name precedence or name hiding.

Here's an example that uses both local and global declarations:

```cpp
/*-----------------------------------------------*/
// This program demonstrates global and local variables.
/*-----------------------------------------------*/
#include <iostream>
using namespace std;

void SomeFunc(float);
const int A = 17;    // A global constant
int b;               // A global variable
int c;               // Another global
```

```cpp
int main()
{
    b = 4;       // Assignment to global b
    c = 6;       // Assignment to global c
    SomeFunc(42.8);
    return 0;
}
```

```cpp
void SomeFunc(float c)   // Prevents access to global c
{
    float b;           // Prevents access to global b
    b = 2.3;           // Assignment to local b
    cout << " A = " << A;   // Output global A (17)
    cout << " b = " << b;   // Output local b (2.3)
    cout << " c = " << c;   // Output local c (42.8)
}
```

In this example, function SomeFunc accesses global constant A but declares its own local variable b and parameter c. Thus the output is

A = 17 b = 2.3 c = 42.8

Local variable b takes precedence over global variable b, effectively hiding global b from the statements in function SomeFunc. Parameter c also blocks access to global variable c from within the function. Function parameters act just like local variables in this respect; that is, parameters have local scope.

## Scope Rules

When you write C++ programs, you rarely declare global variables. There are negative aspects to using global variables, which we discuss later. But when a situation crops up in which you have a compelling need for global variables, it pays to know how C++ handles these declarations. The rules for accessing identifiers that aren't declared locally are called scope rules.

Scope rules The rules that determine where in the program an identifier may be accessed, given the point where that identifier is declared Nonlocal identifier With respect to a given block, any identifier declared outside that block.

In addition to local and global access, the C++ scope rules define what happens when blocks are nested within other blocks. Anything declared in a block that contains a nested block is nonlocal to the inner block. (Global identifiers are nonlocal with respect to all blocks in the program.) If a block accesses any identifier declared outside its own block, it is termed nonlocal access.

Here are the detailed scope rules, excluding class scope and certain language features we have not yet discussed:

- 1. A function name has global scope. Function definitions cannot be nested within function definitions.
- 2. The scope of a function parameter is identical to the scope of a local variable declared in the outermost block of the function body.
- 3. The scope of a global variable or constant extends from its declaration to the end of the file, except as noted in Rule 5.
