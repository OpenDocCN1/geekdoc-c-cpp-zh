# Program 6-1

```
// This program has two functions: main and displayMessage.
#include <iostream>
using namespace std;

/**********************************************************************
 * displayMessage                                                    *
 * This function displays a greeting.                                *
 **********************************************************************/

void displayMessage()
{
   cout << "Hello from the function displayMessage.\n";
}

/**********************************************************************
 * main                                                              *
 **********************************************************************/

int main()
{
   cout << "Hello from main.\n";
   displayMessage(); // Call displayMessage
   cout << "Back in function main again.\n";
   return 0;
}
```

# Program Output

```
Hello from main.
Hello from the function displayMessage.
Back in function main again.
```

The function displayMessage is called by the following statement in line 20:

displayMessage();

This statement is the function call. It is simply the name of the function followed by a set of parentheses and a semicolon. Let’s compare this with the function header:

Function Header ------> void displayMessage()
Function Call -------> displayMessage();

The function header is part of the function definition. It declares the function’s return type, name, and parameter list. It must not be terminated with a semicolon because the definition of the function’s body follows it.

The function call is a statement that executes the function, so it is terminated with a semicolon like all other C++ statements. Notice that the function call does not list the return type and, if the program is not passing data into the function, the parentheses are left empty.

> **NOTE:** Later in this chapter you will see how data can be passed into a function by being listed inside the parentheses.