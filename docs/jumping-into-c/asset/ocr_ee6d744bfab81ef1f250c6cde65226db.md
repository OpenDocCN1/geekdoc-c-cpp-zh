```
void fun ()
{
    // and the global variable is available here
    count_of_function_calls++;
}
int main ()
{
    fun();
    fun();
    fun();
    // and the globla variable is also available here!
    cout << "Function fun was called " << count_of_function_calls << " "
         << "times";
}
```

Sample Code 22: global_variable.cpp

The variable count_of_function_calls begins its scope right before the function fun. The function doStuff does not have access to the variable because the variable was declared after doStuff, and both fun and main do have access because they were declared after the variable.

# A warning about global variables

Global variables might seem like they make things easier, because everyone can use them. But using global variables makes your code more difficult to understand: to know how a global variable is really used, you have to look everywhere! Using a global variable is rarely the right thing to do. You should use them only when you truly need something to be very widely available. Prefer passing arguments to functions, rather than having functions access global variables. Even when you think that a particular thing is going to be globally used, it may turn out later that it isn't.

Take the game board example from earlier—you might decide to create a function to display the board and have that function access a global variable. But what happens if you want to display some board other than the current board—for example, to show an alternative move? Your function doesn't take the board as an argument; it shows only the single global board. Not very convenient!

# Making functions available for use

The rules of scoping that apply to variables—such as a variable being usable only after it is declared—also apply to functions. (Isn't consistency great?)

For example, this program would not compile:

# BAD CODE

```
#include <iostream> // needed for cout
using namespace std;
int main ()
{
    int result = add( 1, 2 );
    cout << "The result is: " << result << '\n';
    cout << "Adding 3 and 4 gives us: " << add( 3, 4 );
}
int add (int x, int y)
```