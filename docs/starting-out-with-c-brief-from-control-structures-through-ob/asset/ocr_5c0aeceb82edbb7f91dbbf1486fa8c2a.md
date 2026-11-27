Function call statements may be used in control structures like loops, if statements, and switch statements. Program 6-2 places the displayMessage function call inside a loop.

# Program 6-2

```
// The function displayMessage is repeatedly called from a loop.
#include <iostream>
using namespace std;

//****************************************************
// Definition of function displayMessage *
// This function displays a greeting. *
//****************************************************

void displayMessage()
{
   cout << "Hello from the function displayMessage.\n";
}

//****************************************************
// Function main *
//****************************************************

int main()
{
   cout << "Hello from main.\n";
   for (int count = 0; count < 5; count++)
      displayMessage(); // Call displayMessage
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
```