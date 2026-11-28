# Program 2-17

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

# Program Output

The size of a short integer is 2 bytes.
The size of a long integer is 4 bytes.
An apple can be eaten in 8 bytes!

# 2.13 More on Variable Assignments and Initialization

CONCEPT: A variable can be assigned a value at the time it is defined. This is called variable initialization.

![](bbox=[0.125, 0.645, 0.205, 0.71])

As you have already seen in many examples, a value is stored in a variable with an assignment statement. For example, the following statement copies the value 12 into the variable unitsSold.

```
unitsSold = 12;
```

The = symbol, as you recall, is called the assignment operator. Operators perform operations on data. The data that operators work with are called operands. The assignment operator has two operands. In the previous statement, the left operand is the variable unitsSold and the right operand is the integer literal 12.

It is important to remember that in an assignment statement, C++ requires the name of the variable receiving the assignment to appear on the left side of the operator. The following statement is incorrect.

```
12 = unitsSold; // Incorrect!
```