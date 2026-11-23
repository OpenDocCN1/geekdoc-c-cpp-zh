# Block Scope Revisited

```
#include <iostream>
using namespace std;

const double GLOBAL_CONST = 1.0;

int function1(int param);

int main()
{
    int x;
    double d = GLOBAL_CONST;
    for (int i = 0; i < 10; i++)
    {
        x = function1(i);
    }
    return 0;
}

int function1(int param)
{
    double y = GLOBAL_CONST;
    ...
    return 0;
}
```

Local and Global scope are examples of Block scope. A variable can be directly accessed only within its scope.

Block scope Variable i has scope from lines 13-16

Local scope to main: Variable x has scope from lines 10-15 and variable d has scope from lines 11-18

Global scope: The constant GLOBAL_CONST has scope from lines 4-25 and the function function1 has scope from lines 6-25

Local scope to function1: Variable param has scope from lines 20-25 and variable y has scope from lines 22-25

lost when the function exits and y goes out of scope because the variable y is destroyed. A repeat call to function1 will not recall the previous value of y, but rather a new y will be created.

In addition to block scope there is also namespace scope and class scope. Class scope is discussed in Chapter 10 and namespace scope in Chapter 12. C++ also defines function prototype scope, which refers to the line of scope for parameters defined in a function prototype. Finally, C++ supports function scope, which is used for labels. Labels are a remnant from the C language and are used with goto statements. Their use is generally shunned because they can result in logic that is difficult to follow, whereas the same task can be performed by loops in an understandable fashion.

# Namespaces Revisited

Thus far, we have started all of our programs with the following two lines:

```
#include <iostream>
using namespace std;
```