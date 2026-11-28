# Program 6-2 (continued)

```
/***********************************************************
 *                                 main                    *
 ***********************************************************/
int main()
{
    cout << "Hello from main.\n";

    for (int count = 0; count < 3; count++)
        displayMessage();     // Call displayMessage

    cout << "Back in function main again.\n";
    return 0;
}
```

# Program Output

```
Hello from main.
Hello from the function displayMessage.
Hello from the function displayMessage.
Hello from the function displayMessage.
Back in function main again.
```

It is possible to have many functions and function calls in a program. Program 6-3 has three functions: main, first, and second.

# Program 6-3

```
// This program has three functions: main, first, and second.
#include <iostream>
using namespace std;

/***********************************************************
 *                                 first                   *
 * This function displays a message.                       *
 ***********************************************************/
void first()
{
    cout << "I am now inside the function first.\n";
}

/***********************************************************
 *                                 second                  *
 * This function displays a message.                       *
 ***********************************************************/
void second()
{
    cout << "I am now inside the function second.\n";
}
```