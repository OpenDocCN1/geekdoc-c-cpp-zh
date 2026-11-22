```
anotherFunction();
cout << "Back in main, num is " << num << endl;
return 0;
}
//******************************************************************
// Definition of anotherFunction
// This function changes the value of the
// global variable num.
//******************************************************************
void anotherFunction()
{
    cout << "In anotherFunction, num is " << num << endl;
    num = 50;
    cout << "But, it is now changed to " << num << endl;
}
```

# Program Output

In main, num is 2
In anotherFunction, num is 2
But, it is now changed to 50
Back in main, num is 50

In Program 17, num is defined outside of all the functions. Because its definition appears before the definitions of main and anotherFunction, both functions have access to it.

Unless you explicitly initialize numeric global variables, they are automatically initialized to zero. Global character variables are initialized to NULL.* The variable globalNum in Program 18 is never set to any value by a statement, but because it is global, it is automatically set to zero.

# Program 18

```
// This program has an uninitialized global variable.

#include <iostream>
using namespace std;

int globalNum; // Global variable, automatically set to zero

int main()
{
    cout << "globalNum is " << globalNum << endl;
    return 0;
}
```

# Program Output

globalNum is 0

> *The NULL character is stored as ASCII code 0.