the entire program. This means that a global variable can be accessed by all functions that are defined after the global variable is defined. Program 6-16 shows two functions, main and anotherFunction, which access the same global variable, num.

# Program 6-16

```
// This program shows that a global variable is visible to all functions
// that appear in a program after the variable's definition.
#include <iostream>
using namespace std;

void anotherFunction(); // Function prototype

int num = 2; // Global variable

int main()
{
    cout << "In main, num is " << num << endl;
    anotherFunction();
    cout << "Back in main, num is " << num << endl;
    return 0;
}

//*********************************************************
// Definition of function anotherFunction. *
// This function changes the value of the global variable num. *
//*********************************************************
void anotherFunction()
{
    cout << "In anotherFunction, num is " << num << endl;
    num = 50;
    cout << "But, it is now changed to " << num << endl;
}
```

Program Output
In main, num is 2
In anotherFunction, num is 10
Now in main, num is 10
Back in main, num is 0

In Program 6-16, num is defined outside of all the functions. Because its definition appears before the definitions of main and anotherFunction, both functions have access to it.