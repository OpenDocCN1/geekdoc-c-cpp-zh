
## 2.10 The C++ string Class

CONCEPT: Standard C++ provides a special data type for storing and working with strings.

Because a char variable can store only one character in its memory location, another data type is needed for a variable able to hold an entire string. Although C++ does not have a built-in data type able to do this, Standard C++ provides something called the string class that allows the programmer to create a string type variable.

### Using the string Class

The first step in using the string class is to #include the string header file. This is accomplished with the following preprocessor directive:

```
#include <string>
```

The next step is to define a string type variable, called a string object. Defining a string object is similar to defining a variable of a primitive type. For example, the following statement defines a string object named movieTitle.

```
string movieTitle;
```

You can assign a string literal to movieTitle with the assignment operator, like this.

```
movieTitle = "Wheels of Fury";
```

And you can use cout to display the value of the movieTitle object, as shown here.

```
cout << "My favorite movie is " << movieTitle << endl;
```

Program 2-15 is a complete program that demonstrates the preceding statements.

```
Program 2-15

1 // This program demonstrates the string class.
2 #include <iostream>
3 #include <string> // Required for the string class.
4 using namespace std;
5
6 int main()
7 {
8 string movieTitle;
9
10 movieTitle = "Wheels of Fury";
11
12 cout << "My favorite movie is " << movieTitle << endl;
13 return 0;
14 }
```

```
Program Output

My favorite movie is Wheels of Fury
```

As you can see, working with string objects is similar to working with variables of other types. Throughout this text we will continue to discuss string class features and capabilities.

## Checkpoint

- 2.19 What are the ASCII codes for the following characters? (Refer to Appendix A.)
- C
- F
- W
- 2.20 Which of the following is a character literal?
- 'B'
- "B"
- 2.21 Assuming the char data type uses 1 byte of memory, how many bytes do each of the following literals use?
- 'Q'
- "Q"
- "Sales"
- '\n'
- 2.22 What is wrong with the following program statement?
- char letter = "Z";
- 2.23 What header file must you include in order to use string objects?
- 2.24 Write a program that stores your name, address, and phone number in three separate string objects. Then display their contents on the screen.

## 2.11 The bool Data Type

CONCEPT: Boolean variables are set to either true or false.

Expressions that have a true or false value are called Boolean expressions, named in honor of English mathematician George Boole (1815–1864).

The bool data type allows you to create variables that hold true or false values. Program 2-16 demonstrates the definition and use of a bool variable. Although it appears that it is storing the words true and false in this variable, it is actually storing 1 or 0. This is because true is a special integer variable whose value is 1 and false is a special integer variable whose value is 0, as you can see from the program output.

### Program 2-16

```
// This program uses Boolean variables.
#include <iostream>
using namespace std;
int main()
{
   bool boolValue;
   boolValue = true;
   cout << boolValue << endl;
   boolValue = false;
   cout << boolValue << endl;
   return 0;
}
```

### Program Output

```
1
0
```

> NOTE: Notice that the words true and false do not have quotation marks around them. This is because they are variables, not strings.

## 2.12 Determining the Size of a Data Type

CONCEPT: The sizeof operator may be used to determine the size of a data type on any system.

Chapter 1 discussed the portability of the C++ language. As you have seen in this chapter, one of the problems of portability is the lack of common sizes of data types on all machines. If you are not sure what the sizes of data types are on your computer, C++ provides a way to find out.

A special operator called sizeof will report the number of bytes of memory used by any data type or variable. Program 2-17 illustrates its use.

The name of the data type or variable is placed inside the parentheses that follow the operator. The operator “returns” the number of bytes used by that item. This operator can be used anywhere you can use an unsigned integer, including in mathematical operations.

### Program 2-17

```
// This program displays the size of various data types.
#include <iostream>
using namespace std;
int main()
{
   double apple;
   cout << "The size of a short integer is " << sizeof(short)
        << " bytes.\n";
   cout << "The size of a long integer is " << sizeof(long)
        << " bytes.\n";
   cout << "An apple can be eaten in " << sizeof(apple)
        << " bytes!\n";
   return 0;
}
```

### Program Output

The size of a short integer is 2 bytes.
The size of a long integer is 4 bytes.
An apple can be eaten in 8 bytes!

## 2.13 More on Variable Assignments and Initialization

CONCEPT: A variable can be assigned a value at the time it is defined. This is called variable initialization.

![](img/b0fd593dc94af7459b788a558d2ae110_93_0.png)

As you have already seen in many examples, a value is stored in a variable with an assignment statement. For example, the following statement copies the value 12 into the variable unitsSold.

```
unitsSold = 12;
```

The = symbol, as you recall, is called the assignment operator. Operators perform operations on data. The data that operators work with are called operands. The assignment operator has two operands. In the previous statement, the left operand is the variable unitsSold and the right operand is the integer literal 12.

It is important to remember that in an assignment statement, C++ requires the name of the variable receiving the assignment to appear on the left side of the operator. The following statement is incorrect.

```
12 = unitsSold; // Incorrect!
```

In C++ terminology, the operand on the left side of the = symbol must be an lvalue. An lvalue is something that identifies a place in memory whose contents may be changed, so a new value can be stored there. Most of the time the lvalue will be a variable name. It is called an lvalue because it is a value that may appear on the left-hand side of an assignment operator.

The operand on the right side of the = symbol must be an rvalue. An rvalue is any expression that has a value. This could be a single number, like 12, the result of a calculation, such as 4 + 8, or the name of a variable. The assignment statement evaluates the expression on the right-hand side to get the value of the rvalue and then puts it in the memory location identified by the lvalue. If the integer variable quantity has the value 12, all three of the following statements assign the value 12 to the unitsSold variable.

```
unitsSold = 12;
unitsSold = 4 + 8;
unitsSold = quantity;
```

You have also seen that it is possible to assign values to variables when they are defined. This was done in Programs 2-10 and 2-11. When a value is stored in a variable at the time it is defined, it is called initialization. If multiple variables are defined in the same statement, it is possible to initialize some of them without having to initialize all of them. Program 2-18 illustrates this.

### Program 2-18

```
// This program shows variable initialization.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string month = "February";   // month is initialized to "February"
   int year,                     // year is not initialized
       days = 29;                // days is initialized to 29

   year = 1776;                  // Now year is assigned a value

   cout << "In " << year << " " << month
       << " had " << days << " days.\n";

   return 0;
}
```

### Program Output

In 1776 February had 29 days.

### Declaring Variables with the auto Keyword

C++ 11 introduces an alternative way to define variables by using the auto keyword and an initialization value. Here is an example:

```
auto amount = 100;
```

Notice that the name of the variable has the keyword auto in front of it, instead of a data type. This tells the compiler to determine the variable’s data type from the initialization value. In this example the initialization value, 100, is an int, so amount will be an int variable. Here are other examples:

```
auto stockCode = 'D';
auto customerNum = 459L;
```

The variable stockCode will be a char because its initialization value, ‘D’, is a char and the variable customerNum will be a long int because its initialization value, 459L, is a long.

```
auto quarter2 = quarter1;
```

Variable quarter2 will be the same data type as previously defined variable quarter1.

```
auto numEggs = 12;
auto interestRate = 12.0;
```

The variable numEggs will be an int because its initialization value, 12, is an int, but the variable interestRate will be a double because its initialization value, 12.0, is a double. This illustrates that when you want the variable you are defining with the auto keyword to be a double, you must be sure to include a decimal point in the initialization value.

These examples show how to use the auto keyword, but they don’t really show its usefulness. The auto keyword is intended to simplify the syntax of declarations that are more complex than the ones shown here. Later in the book you will see examples of how its use can improve the readability of complex definition statements.

## Scope

CONCEPT: A variable’s scope is the part of the program that has access to the variable.

Every variable has a scope. The scope of a variable is the part of the program where it may be used. The rules that define a variable’s scope are complex, and we will just introduce the concept here. Later we will cover this topic in more depth.

The first rule of scope is that a variable cannot be used in any part of the program before it is defined. Program 2-19 illustrates this.
