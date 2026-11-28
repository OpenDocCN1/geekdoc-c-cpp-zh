# Program 6-16 (continued)

```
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

In Program 6-16, num is defined outside of all the functions. Because its definition appears before the definitions of main and anotherFunction, both functions have access to it.

In C++, unless you explicitly initialize numeric global variables, they are automatically initialized to zero. Global character variables are initialized to NULL.* In Program 6-17 the variable globalNum is never set to any value by a statement, but because it is global it is automatically set to zero.

# Program 6-17

```
// This program has an uninitialized global variable.
#include <iostream>
using namespace std;

int globalNum; // Global variable automatically set to zero

int main()
{
    cout << "globalNum is " << globalNum << endl;
    return 0;
}
```

# Program Output

globalNum is 0

> NOTE: Remember that local variables are not automatically initialized as global variables are. The programmer must handle this.

Although global variables can be useful, you should restrict your use of them. When beginning students first learn to write programs with multiple functions, they are sometimes tempted to make all their variables global. This is usually because global variables can be accessed by any function in the program without being passed as arguments. Although this approach might make a program easier to create, it usually causes problems later.

* The NULL character is stored as ASCII 0.