The code-block following the `try` keyword is the code that is a part of the code required by the semantics of the program. However, an exception condition may occur in this part of the code. For example, there is a division operation on a variable whose value could be zero, or a memory request is made, which may or may not receive the required memory.

The handler-list may consist of zero, one, or multiple handlers, each of which handles a different type of exception variable. Each handler starts with the keyword `catch` and is followed by declaring an exception variable and a block of code. The variable will be used to receive the "return" value of a `throw` statement in the `try` statement. The code-block in the `catch` statement will handle the exception in a specific way (e.g., print an error message of the value of the exception variable).

The `throw` statement is similar to a `return` statement. It is normally used in the `try` statement to exit (return from) the block and possibly to pass a value to an exception variable. Multiple `throw` statements can be used. If the types of the return values are different, different exception handlers (multiple `catch` statements) must be used. We can also consider that `catch` is a function, and a `throw` statement is a function call to a `catch` function. Since there can be multiple `catch` statements, `catch` is an overloaded function with different parameter types. The value in the `throw` statement will be parameter-passed to the `catch` function.

The following program illustrates the application of the exception statements:

```
#include <iostream>
using namespace std; // It includes <stdexcept> library
int main() {
    int *queue, n;
    cout << "Enter queue-size >= 10: " << '\n';
    cin >> n;
    try {
        if (n < 10)
            throw -1; // return an integer value
        queue = new int[n];
        if(queue == 0 )
            throw "heap allocation failed!";
    }
    catch( char * se ) {
        cout << "Exception: " << se << '\n'; // return a string
    }
    catch( int ie ) {
        cout << "Exception: " << ie << " too small" << '\n';
    }
    // ...
    return 0;
}
```

In this program, there are two `throw` statements, handling two different exception situations, respectively. One returns an integer value and the other returns a string. Thus, two `catch` statements (two exception handlers) are necessary. The integer return value will be passed to the integer exception variable `ie`, and the string return value will be passed to the string exception variable `se`.