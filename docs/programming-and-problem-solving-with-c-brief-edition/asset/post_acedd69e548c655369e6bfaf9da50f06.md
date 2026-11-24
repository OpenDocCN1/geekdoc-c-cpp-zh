
## Naming Elements: Declarations

Identifiers can be used to name both constants and variables. In other words, an identifier can be the name of a memory location whose contents are not allowed to change or it can be the name of a memory location whose contents can change.

How do we tell the computer what an identifier represents? By using a declaration, a statement that associates a name (an identifier) with a description of an element in a C++ program (just as a dictionary definition associates a name with a description of the thing being named). In a declaration, we name an identifier and indicate what it represents. For example, the LeapYear program uses the declaration

> Declaration A statement that associates an identifier with a data object, a function, or a data type so that the programmer can refer to that item by name.

```
int year;
```

to announce that year is the name of a variable whose contents are of type int. When we declare a variable, the compiler picks a location in memory to be associated with the identifier. We don't have to know the actual address of the memory location because the computer automatically keeps track of it for us.

Suppose that when we mailed a letter, we only had to put a person's name on it and the post office would look up the address. Of course, everybody in the world would need a different name; otherwise, the post office wouldn't be able to figure out whose address was whose. The same is true in C++. Each identifier can represent just one thing (except under special circumstances, which we talk about in Chapters 7 and 8). Every identifier you use in a program must be different from all others.

Constants and variables are collectively called data objects. Both data objects and the actual instructions in a program are stored in various memory locations. You have seen that a group of instructions—a function—can be given a name. A name also can be associated with a programmer-defined data type.

In C++, you must declare every identifier before it is used. This practice allows the compiler to verify that the use of the identifier is consistent with what it was declared to be. If you declare an identifier to be a constant and later try to change its value, for example, the compiler detects this inconsistency and issues an error message.

There is a different form of declaration statement for each kind of data object, function, or data type in C++. The forms of declarations for variables and constants are introduced here; others are covered in later chapters.

## Variables

A program operates on data, which is stored in memory. While a program is executing, different values may be stored in the same memory location at different times. This kind of memory location is called a variable, and its content is the variable value. The symbolic name that we associate with a memory location is the variable name or variable identifier (see FIGURE 2.1). In practice, we often refer to the variable name more briefly as the variable.

> Variable A location in memory, referenced by an identifier, that contains a data value that can be changed.

Declaring a variable means specifying both the variable's name and its data type. The declaration tells the compiler to associate a name with a memory location whose contents are of a specific type (for example, char or string). The following statement declares myChar to be a variable of type char:

```
char myChar;
```

![](img/2f70687b46b1c97cd2f65c31b526af4b_81_0.png)

In C++, a variable can contain a data value only of the type specified in its declaration. Because of the preceding declaration, the variable `myChar` can contain _only_ a char value. If the C++ compiler comes across an instruction that tries to store a float value into `myChar`, it generates extra instructions to convert the float value to the proper type. In Chapter 3, we examine how such type conversions take place.

Here's the syntax template for a variable declaration:

```
VariableDeclaration
DataType Identifier [= Identifier] ... ;
```

where DataType is the name of a data type such as `char` or `string`. Notice that a variable declaration always ends with a semicolon.

From the syntax template, you can see that it is possible to declare several variables in one statement:

```
char letter, middleInitial, ch;
```

Here, all three variables are declared to be `char` variables. Our preference, though, is to declare each variable with a separate statement:

```
char letter;
char middleInitial;
char ch;
```

This form makes it easier when modifying a program, to add new variables to the list or delete ones you no longer want.

Declaring each variable with a separate statement also allows you to attach comments to the right of each declaration, as shown here:

```
float payRate; // Employee's pay rate
float hours; // Hours worked
float wages; // Wages earned
int empNum; // Employee ID number
```

These declarations tell the compiler to reserve memory space for three `float` variables—payRate, hours, and wages—and one `int` variable, empNum. The comments explain to someone reading the program what each variable represents.

Now that we've seen how to declare variables in C++, let's look at how to declare constants.

## Constants

All single characters (enclosed in single quotes) and strings (enclosed in double quotes) are constants.

```
'A' 'e' "Howdy boys" "Please enter an employee number:"
```

In C++, as in mathematics, a constant is something whose value never changes. When we use the actual value of a constant in a program, we are using a literal value (or literal).

> Literal value Any constant value written in a program. Named constant (symbolic constant) A location in memory, referenced by an identifier, that contains a data value that cannot be changed.

An alternative to the literal constant is the named constant (or symbolic constant), which is introduced in a declaration statement. A named constant is just another way of representing a literal value. Instead of using the literal value in an instruction, we give it a name in a declaration statement, then use that name in the instruction. For example, we can write an instruction that prints the title of this book using the literal string "Programming and Problem Solving with C++". Alternatively, we can declare a named constant called BOOK_TITLE that equals the same string and then use the constant name in the instruction. That is, we can use either

```
"Programming and Problem Solving with C++"
```

or

```
BOOK_TITLE
```

in the instruction.

Using a literal value may seem easier than declaring a named constant and then referring to it. But, in fact, named constants make a program easier to read because they make the meaning clearer. Named constants also make it easier to change a program at a later time.

Here is the syntax template for a constant declaration:

### ConstantDeclaration

```
const DataType Identifier = LiteralValue;
```

Notice that the reserved word const begins the declaration, and an equal sign (=) appears between the identifier and the literal value.

The following are examples of constant declarations:

```
const string STARS = "******";
const char BLANK = ' ';
const string BOOK_TITLE = "Programming and Problem Solving with C++";
const string MESSAGE = "Error condition";
```

As we have done above, many C++ programmers capitalize the entire identifier of a named constant and separate the English words with an underscore. The idea is to let the reader quickly distinguish between variable names and constant names when they appear in the middle of a program.

It's a good idea to add comments to constant declarations as well as variable declarations. We describe in comments what each constant represents:

```
const float MAX_HOURS = 40.0; // Maximum normal work hours
const float OVERTIME = 1.5; // Overtime pay rate factor
```

Here is a program that contains just declarations:

```
//********************************************************
// This program contains only declarations.
//********************************************************
#include <iostream>
#include <string>
using namespace std;

int main()
{
    const string NAME = "Susy Sunshine";
    const char INITIAL = 'S';
    const float TAX_RATE = 12.5;
    float hourlyWage;
    int numberOfDependents;
    string jobDescription;
    // Rest of program
}
```

## MATTERS OF STYLE Capitalization of Identifiers

Programmers often use capitalization as a quick visual clue to what an identifier represents. Different programmers adopt different conventions for using uppercase and lowercase letters. Some people use only lowercase letters, separating the English words in an identifier with the underscore character.

![](img/2f70687b46b1c97cd2f65c31b526af4b_83_0.png)

- pay_rate emp_num pay_file

The conventions we use in this book are as follows:

- For identifiers representing variables, we begin with a lowercase letter and capitalize each successive English word.

- lengthInYards middleInitial hours

- Names of programmer-written functions and programmer-defined data types (which we examine later in the book) are capitalized in the same manner as variable names, except that they begin with capital letters.

- CalcPay(payRate, hours, wages) Cube(27) MyDataType
