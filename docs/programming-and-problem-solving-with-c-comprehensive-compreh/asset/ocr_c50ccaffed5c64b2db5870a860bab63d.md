Local variable A variable declared within a block and not accessible outside of that block.

In contrast to local variables, variables declared outside of all the functions in a program are called global variables. We return to the topic of global variables in Chapter 9.

Local variables occupy memory space only while the function is executing. At the moment the function is called, memory space is created for its local variables. When the function returns, its local variables are destroyed.3 Therefore, every time the function is called, its local variables start out with their values undefined. Because every call to a function is independent of every other call to that same function, you must initialize the local variables within the function itself. Also, because local variables are destroyed when the function returns, you cannot use them to store values between calls to the function.

The following code segment illustrates each of the parts of the function declaration and calling mechanism that we have discussed.

```
#include <iostream>
using namespace std;

void TryThis(int, int, float); // Function prototype for TryThis

int main() // Function definition for main
{
    int int1; // Variables local to main
    int int2;
    float someFloat;
    ...
    TryThis(int1, int2, someFloat); // Function call with three arguments
    ...
}

void TryThis(int param1, int param2, float param3) // Function definition for TryThis with three parameters
{
    int i; // Variables local to TryThis
    float x;
    ...
}
```

# The Return Statement

The main function uses the statement

```
return 0;
```