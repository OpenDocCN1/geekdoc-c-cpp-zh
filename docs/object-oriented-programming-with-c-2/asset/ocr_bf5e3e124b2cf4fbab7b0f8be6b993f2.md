# Program 12.2 To Illustrate a Macro Definition

```
#define ACCEPT cout << "Enter two numbers \n"
#include <iostream.h>

int main(void)
{
    int a, b;

    ACCEPT;

    /* Expanded to cout << "Enter two numbers \n" by the preprocessor */
    cin >> a >> b;
    cout << "a = " << a << "b = " << b << "\n";
    return 0;
}
```

Input-Output:
Enter two numbers
4 5
a = 4 b = 5

Note: We can use const qualifier also to define constants.

# 12.3.1 Macros with Arguments

The preprocessor permits us to pass arguments to macros in much the same way as we pass arguments to functions. Let us now explore the possibility of passing arguments to macros and understand how macros with arguments are helpful.

Consider the following C++ statement:

```
if ( a > 0) a = a + 1
```

If we are to assign a symbolic name for this, we would define a macro INCREMENT_A as follows:

```
#define INCREMENT_A if ( a > 0) a = a + 1
```

Consider another C++ conditional statement:

```
if ( b > 0) b = b + 1
```

If we are to assign a symbolic name for the statement, we can define another macro INCREMENT_B as follows:

```
#define INCREMENT_B if ( b > 0) b = b + 1
```

As can be seen, both the statements have the same structure except the variable names. Here, we can define only one macro by name INCREMENT with an argument and it can represent both the conditional statements considered earlier. The macro is defined as follows:

```
#define INCREMENT(x) if ( x > 0 ) x = x + 1
```