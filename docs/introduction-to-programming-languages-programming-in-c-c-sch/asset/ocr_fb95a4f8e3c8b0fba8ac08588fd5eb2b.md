For example:

```
int i = 0, j, k;
const double pi = 3.1415926;
float x = 3.0, y, z = 2.5;
```

The general form of function declaration in C/C++ is

```
typename function_name(typename name, ..., typename name) { <body> }
```

The typename before the function_name specifies the return-value type of the function. The list in the parentheses is the list of parameters with their types. If a function does not return a value, we can either write the type name void or write nothing. Similarly, if a function does not have any parameter, we can either write void or nothing in the parentheses.

For example, the following program declares a max() function that returns the larger value between two parameter values. The function is called twice in the main() function.

```
#include <stdio.h>
int max(int first, int second) { // function declaration
    if (first > second)
        return first;
    else return second;
}
void main (void) { // main function
    int i = 7, j = 5, k = 12, f;
    f = max(i, j); // function call
    f = max(k, f); // call the function again with different parameters
}
```

# 2.3.2 Scope rule

The scope rule of a C/C++ declaration: The scope of a variable is from its declaration to the end of the block defined by a pair of curly braces. The idea of the scope rule is declare-before-use: any variables or functions must be declared before they can be used. For example:

```
{
    int height = 6; int width = 6;
    int area = height*width;
    . . .
} // block ends
```

In this example, the variable area is initialized to height*width, which are declared just before the area is declared. According to the scope rule, the declaration is correct. On the other hand, if we swap the order of the first two lines

```
{
    int area = height*width;
    int height = 6; int width = 6;
    . . .
} // block ends
```