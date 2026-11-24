+   2. Local scope. The scope of an identifier declared inside a block extends from the point of declaration to the end of that block. Also, the scope of a function parameter extends from where it is declared in the heading to the end of the function body. You can think of a function parameter's scope as being the same as if it was a local variable declared before anything else in function body.

+   3. Global scope. The scope of an identifier declared outside all functions and classes extends from the point of declaration to the end of the entire file containing the program code.

C++ function names have global scope. (We discuss an exception to this rule in Chapter 12.) Once a function name has been declared, it can be invoked by any other function in the rest of the program. In C++, there is no such thing as a local function—that is, you cannot nest a function definition inside another function definition.

Global variables and constants are those declared outside all functions. In the following code fragment, gamma is a global variable and can be accessed directly by statements in main and SomeFunc:

```
int gamma;      // Global variable

int main()
{
    gamma = 3;
    .
    .
    .
}

void SomeFunc()
{
    gamma = 5;
    .
    .
    .
}
```

> Name precedence The precedence that a local identifier in a function has over a global identifier with the same name in any references that the function makes to that identifier; also called name hiding.

When a function declares a local identifier with the same name as a global identifier, the local identifier takes precedence within the function.

This principle is called name precedence or name hiding.

Here's an example that uses both local and global declarations:

```
/*-----------------------------------------------*/
// This program demonstrates global and local variables.
/*-----------------------------------------------*/
#include <iostream>
using namespace std;

void SomeFunc(float);
const int A = 17;    // A global constant
int b;               // A global variable
int c;               // Another global
```