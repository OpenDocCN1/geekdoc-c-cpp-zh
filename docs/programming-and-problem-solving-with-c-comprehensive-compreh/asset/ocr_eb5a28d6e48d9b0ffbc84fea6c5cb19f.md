```
//*******************************************************************
// This program demonstrates global and local variables.
//*******************************************************************
#include <iostream>
using namespace std;

void SomeFunc(float);

const int A = 17;       // A global constant
int b;                  // A global variable
int c;                  // Another global

int main()
{
    b = 4;              // Assignment to global b
    c = 6;              // Assignment to global c
    SomeFunc(42.8);     // Assignment to global c
    return 0;
}
//*******************************************************************
void SomeFunc(float c)   // Prevents access to global c
{
    float b;            // Prevents access to global b

    b = 2.3;            // Assignment to local b
    cout << " A = " << A;   // Output global A (17)
    cout << " b = " << b;   // Output local b (2.3)
    cout << " c = " << c;   // Output local c (42.8)
}
```

In this example, function SomeFunc accesses global constant A but declares its own local variable b and parameter c. Thus the output is

**A = 17 b = 2.3 c = 42.8**

Local variable b takes precedence over global variable b, effectively hiding global b from the statements in function SomeFunc. Parameter c also blocks access to global variable c from within the function. Function parameters act just like local variables in this respect; that is, parameters have local scope.

# Scope Rules

When you write C++ programs, you rarely declare global variables. There are negative aspects to using global variables, which we discuss later. But when a situation crops up in which you have a compelling need for global variables, it