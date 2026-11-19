```
int main()
{
    int i = j = k = 1;

    return 0;
}
```

# ## 2.7 Named Constants

*A named constant is an identifier that represents a permanent value.*

The value of a variable may change during the execution of a program, but a named constant, or simply constant, represents permanent data that never changes. In our ComputeArea program, \(\pi\) is a constant. If you use it frequently, you don't want to keep typing 3.14159; instead, you can declare a constant for \(\pi\). Here is the syntax for declaring a constant:

```
const datatype CONSTANTNAME = value;
```

A constant must be declared and initialized in the same statement. The word const is a C++ keyword for declaring a constant. For example, you may declare \(\pi\) as a constant and rewrite Listing 2.2 as shown in Listing 2.4.

# ### LISTING 2.4 ComputeAreaWithConstant.cpp

```
#include <iostream>
using namespace std;

int main()
{
    const double PI = 3.14159;

    // Step 1: Read in radius
    double radius;
    cout << "Enter a radius: ";
    cin >> radius;

    // Step 2: Compute area
    double area = radius * radius * PI;

    // Step 3: Display the area
    cout << "The area is ";
    cout << area << endl;

    return 0;
}
```

**Key Point** constant

**Caution** By convention, constants are named in uppercase: PI, not pi or Pi.

**Note** There are three benefits of using constants: (1) you don't have to repeatedly type the same value; (2) if you have to change the constant value (e.g., from 3.14 to 3.14159 for PI), you need change it only in a single location in the source code; (3) descriptive constant names make the program easy to read.