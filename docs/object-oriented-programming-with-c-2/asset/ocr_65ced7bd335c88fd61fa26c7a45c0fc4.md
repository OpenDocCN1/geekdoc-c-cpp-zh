# EXAMPLE

```
#define PI 3.14
```

assigns the symbolic name PI to the constant value 3.14.

Global variables are those which are required to be accessed by all the functions defined after their declaration. So, the variables declared before the main() can be accessed by all the functions, which follow their declaration.

All the above parts are optional, they can be used only when they are required. They can appear in any order. Then comes the function main(). Every C++ program will have one main(). This is where the execution of a program starts and ends with. Opening brace { of the main() marks the physical beginning of a program and the closing brace } marks the physical end of the program. The statements enclosed within the opening brace and the closing brace form the body of the main(). It consists of two parts. 1. Local variables declaration, where all the variables, which are accessed only by the main() are declared and 2. Statements, which includes the executable statements. The executable statements can be calls to different functions also.

After the closing brace of the main(), user-defined functions, if any, can be defined. The word int before the main() indicates that the main() returns an int value to its caller, the underlying operating system and the word void within the parentheses indicate that the main() does not require any inputs from the calling program.

A C++ program in its simplest form appears as follows:

```
#include <iostream.h>
int main(void)
{
    statements
    return 0;
}
```

The inclusion of the header file iostream.h is mandatory to use the input and output facility. There should be at least one statement in the body of the main().

# 2.3 Sample Programs

| Program 2.1 |

```
#include <iostream.h>
int main(void)
{
    cout << "Data Encapsulation\n";
    cout << "Inheritance\n";
    cout << "Polymorphism";
    return 0;
}
```