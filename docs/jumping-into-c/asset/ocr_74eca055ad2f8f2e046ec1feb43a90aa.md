# Chapter 3: User Interaction and Saving Information with Variables

So far you've learned how to write a simple program to display information typed in by you, the programmer, and how to describe your program with comments. That's great, but what if you want to interact with your user?

To interact with your user, you need to accept input, information that comes from outside the program. To do that, you must have a place to store that input. In programming, input, as well as other data, is stored in variables. There are several different types of variables that store different kinds of information (e.g. numbers versus letters); when you tell the compiler you are declaring a variable, you must include the data type, or just type, along with the name of the variable.

The most common basic types available to you are char, int, and double. A variable of type char stores a single character, variables of type int store integers (numbers without decimal places), and variables of type double store numbers with decimal places (weird name, eh?). Each of these variable types is the keyword that you use when you declare a variable.

# Declaring variables in C++

Before you can use a variable, you need to tell the compiler about it by declaring it (the compiler is very picky about being told about things in advance). To declare a variable you use the syntax "type <name>;" (notice that semicolon again!)

Here are some examples of declaring variables:

```
int whole_number;
char letter;
double number_with_decimals;
```

You can declare multiple variables of the same type on the same line; each variable name should be separated by a comma.

```
int a, b, c, d;
```

I recommend declaring each variable on its own line, though, to make it easier to read.

# Using variables

Ok, so you now know how to tell the compiler about variables, but what about using them?

You use cin (pronounced "see in") to accept input, and it is followed by an insertion operator going in the other direction, >>, followed by the variable into which you want to "insert" the value typed by the user.

Here is a sample program demonstrating using a variable:

```
#include <iostream>
using namespace std;
int main ()
{
    int thisisanumber;
```