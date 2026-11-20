```
int main()
{
    int y = 4;
    changeArgument( y ); // y will be unharmed by the function call
    cout << y; // still prints 4
}
Sample Code 21:local_variable.cpp
```

The scope of a variable can be even narrower than an entire function. Every set of curly braces defines a new, more narrow scope. For example:

```
int divide (int numerator, int denominator)
{
    if ( 0 == denominator )
    {
        int result = 0;
        return result;
    }
    int result = numerator / denominator;
    return result;
}
```

The first declaration of result is in scope only within the if statement's curly braces. The second declaration of result is in scope only from the place where it was declared to the end of the function. In general, the compiler won't stop you from creating two variables with the same name, as long as they are used in different scopes. In cases such as in the divide function, multiple variables with the same name in similar scopes can be confusing to someone trying to understand the code.

Any variable declared in the scope of a function, or inside of a block, is called a **local variable**. You can also have variables that are available more widely, called **global variables**.

# Global variables

Sometimes you want to have a single variable that is available to all of your functions. For example, if you have a board game, you might want to store the board as a global variable so that you can have multiple functions that use the board without having to pass it around all the time.

You can accomplish this by using a global variable. A **global variable** is a variable that is declared outside of any function. These variables are available everywhere in the program past the point of the variable's declaration.

Here's a basic example of a global variable showing how you declare it, and how you can use it.

```
#include <iostream>

using namespace std;

int doStuff () // just a small function to demonstrate scope
{
    return 2 + 3;
}

// global variables can be initialized just like other variables
int count_of_function_calls = 0;
```