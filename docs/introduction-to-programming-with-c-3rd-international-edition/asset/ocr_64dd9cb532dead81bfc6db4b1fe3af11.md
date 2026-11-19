Though the class members can be in any order, the common style in C++ is to place public members first and then private members.

This section discusses the scope rules of all the variables in the context of a class. You can declare a variable for data field only once, but you can declare the same variable name in a function many times in different functions.

Local variables are declared and used inside a function locally. If a local variable has the same name as a data field, the local variable takes precedence, and the data field with the same name is hidden. For example, the program in Listing 9.12, x is defined as a data field and as a local variable in the function.

# # LISTING 9.12 HideDataField.cpp

```
```cpp
#include <iostream>
using namespace std;

class Foo
{
public:
    int x; // Data field
    int y; // Data field

    Foo()
    {
        x = 10;
        y = 10;
    }

    void p()
    {
        int x = 20; // Local variable
        cout << "x is " << x << endl;
        cout << "y is " << y << endl;
    }
}

int main()
{
    Foo foo;
    foo.p();

    return 0;
}
```
```

```
x is 20
y is 10
```

Why is the printout 20 for x and 10 for y? Here is why:

+   - x is declared as a data field in the Foo class, but is also defined as a local variable in the function p() with an initial value of 20. The latter x is displayed to the console in line 19.
+   - y is declared as a data field, so it is accessible inside function p().