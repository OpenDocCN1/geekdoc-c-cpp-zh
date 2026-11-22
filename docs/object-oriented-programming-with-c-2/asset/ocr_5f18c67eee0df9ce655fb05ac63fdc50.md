Some more examples of reference variables created at the time of declaration are:

int x[10];
int &y = x[3];

Here, y is made a reference variable for the array element x[3].

int &m = 5;

Here m is made a reference variable to the location where the constant 5 is stored.

char &c = '\n';

Here, c is made a reference variable to the unknown location allocated to the new line character. Here c refers to a constant.

Reference variables become handy in implementing call by reference, a function call mechanism. Here, the formal arguments to functions are made reference variables. The arguments thus become aliases for the corresponding actual arguments.

# ## 7.16.1 Call by Value and Call by Reference

In our earlier programs, which involve functions with arguments, we passed the values of actual arguments. The mechanism of calling a function by passing values is called **call by value**. We now discuss passing reference variables as arguments to functions. The mechanism of calling a function by passing references is called **call by reference**. If a function is to be passed a reference, it has to be reflected in the argument-list of the function prototype (if used) and the header of the function definition.

# ### EXAMPLE

void display(int&);

The function prototype indicates that the function `display()` requires a reference to `int` as its argument.

void display(int& p)
{
    statements;
}

Note the type of the formal argument `p` in the definition of the `display()`. It is rightly declared to be a reference to `int` type.

The call to the `display()` would be as follows:

display(a);

where `a` is a variable of `int` type belonging to the calling program.

# ### Program 7.19 To Illustrate Call by Value and Call by Reference

```
#include <iostream.h>
void inc(int&);
void inc(int&);
int main(void)
{
    int a = 10;
```