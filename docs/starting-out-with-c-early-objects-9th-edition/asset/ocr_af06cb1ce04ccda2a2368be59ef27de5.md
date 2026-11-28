# 6.3 Function Prototypes

CONCEPT: A function prototype eliminates the need to place a function definition before all calls to the function.

Before the compiler encounters a call to a particular function, it must already know certain things about the function. In particular, it must know the number of parameters the function uses, the data type of each parameter, and the return type of the function. This is normally done by including a function prototype for each function in the program except for main. A prototype is never needed for main because it is the starting point of the program.

The functions you have seen in this chapter so far did not receive any information from the function that called them, so they had no parameters. And except for main, they did not return any information, so their return type was void. Let's take a closer look at the prototype for the displayMessage function in Program 6-1:

```
void displayMessage();
```

This prototype looks similar to the function header, except there is a semicolon at the end. The statement tells the compiler that the function displayMessage uses no parameters and has a void return type, meaning it doesn't return a value.

Notice that the prototype for the displayMessage function in Program 6-1 was placed above the main function. Without its prototype there to provide the needed information for the compiler, the entire displayMessage function definition would have to come before the main function in order to be called. Program 6-5 revises Program 6-1 to show how it would need to be reorganized if it didn't have a function prototype.

```
Program 6-5

// This program has two functions, main and displayMessage.
// There is no prototype for displayMessage, so it must be
// placed before the main function in order to be called.
#include <iostream>
using namespace std;

/*****************************************************************
 *                      displayMessage                       *
 * This function displays a greeting.                        *
 ****************************************************************/
void displayMessage()
{
   cout << "Hello from the displayMessage function.\n";
}

/*****************************************************************
 *                              main                           *
 ****************************************************************/
```