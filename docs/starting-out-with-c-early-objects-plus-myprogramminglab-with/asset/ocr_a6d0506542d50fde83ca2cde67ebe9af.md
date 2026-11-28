As you have already seen in several examples, a value is stored in a variable with an assignment statement. For example, the following statement copies the value 12 into the variable unitsSold.

unitsSold = 12;

The = symbol, as you recall, is called the assignment operator. Operators perform operations on data. The data that operators work with are called operands. The assignment operator has two operands. In the previous statement, the operands are unitsSold and 12.

It is important to remember that in an assignment statement, C++ requires the name of the variable receiving the assignment to appear on the left side of the operator. The following statement is incorrect.

12 = unitsSold; // Incorrect!

In C++ terminology, the operand on the left side of the = symbol must be an lvalue. An lvalue is something that identifies a place in memory whose contents may be changed, so a new value can be stored there. Most of the time the lvalue will be a variable name. It is called an lvalue because it is a value that may appear on the left-hand side of an assignment operator.

The operand on the right side of the = symbol must be an rvalue. An rvalue is any expression that has a value. This could be a single number, like 12, or the result of a calculation, such as 4 + 8. The assignment statement evaluates the expression on the right-hand side to get the value of the rvalue and then puts it in the memory location identified by the lvalue. Both of the following statements assign the value 12 to the unitsSold variable.

unitsSold = 12;
unitsSold = 4 + 8;

You have also seen that it is possible to assign values to variables when they are defined. This is called initialization. When multiple variables are defined in the same statement, it is possible to initialize some of them without having to initialize all of them. Program 2-18 illustrates this.

# Program 2-18

```
// This program shows variable initialization.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string month = "February";   // month is initialized to "February"
   int year,                    // year is not initialized
       days = 28;               // days is initialized to 28

   year = 2007;                 // Now year is assigned a value

   cout << "In " << year << " " << month
        << " had " << days << " days.\n";
   return 0;
}
```

# Program Output

In 2007 February had 28 days.