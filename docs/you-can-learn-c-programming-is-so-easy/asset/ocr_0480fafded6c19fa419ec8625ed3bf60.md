a special specifier that indicates
absence of type.

```
// void function example
#include <iostream>
using namespace std;
void printmessage ()
{
    cout << "I'm a function!";
}
int main ()
{
    printmessage ();
    return 0;
}
```

void can also be used in the function's parameter list to explicitly specify that we want the function to take no actual parameters when it is called. For example, function printmessage could have been declared as:

```
void printmessage (void)
{
    cout << "I'm a function!";
}
```

Although it is optional to specify void in the parameter list. In C++, a parameter list can simply be left blank if we want a function with no parameters.

I'm a function!