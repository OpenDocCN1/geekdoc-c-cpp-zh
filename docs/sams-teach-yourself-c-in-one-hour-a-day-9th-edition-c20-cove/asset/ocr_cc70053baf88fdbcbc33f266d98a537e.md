16_m (miles) or 10_km (kilometers), and so on.

The suffixes _F, _C, _m, and _km are called user-defined literals and are explained in Lesson 12, "Operator Types and Operator Overloading," after the prerequisite concepts are explained.

# Declaring Variables as Constants Using const

The most important type of constants in C++ are declared by using the keyword const before the variable type. The syntax of a generic declaration looks like this:

```
const type-name constant-name = value;
```

Listing 3.7 shows a simple application that displays the value of a constant called pi.

# Input

# Listing 3.7 Declaring a Constant Called pi

```
#include <iostream>

int main()
{
    using namespace std;

    const double pi = 22.0 / 7;

    cout << "The value of constant pi is: " << pi << endl;

    // Uncomment next line to fail compilation
    // pi = 345; // error, assignment to a constant

    return 0;
}
```

# Output

The value of constant pi is: 3.14286

# Analysis

Note the declaration of the constant pi in Line 7. You use the const keyword to tell the compiler that pi is a constant of type double. If you uncomment Line 11, which assigns a value to a constant, you get a compile failure that says something similar to, "You cannot assign to a variable that is const." Thus, using constants is a powerful way to ensure that certain data cannot be modified.