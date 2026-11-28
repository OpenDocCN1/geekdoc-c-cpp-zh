# ## Control Flow Statements: Break and Continue

In addition to conditional statements and loops, control flow statements such as `break` and `continue` provide additional control over the flow of execution within loops.

The `break` statement is used to terminate the current loop and continue with the next statement outside the loop. It can be useful for prematurely exiting a loop under certain conditions. Here's an example:

```
```cpp
#include <iostream>

int main() {
    for (int i = 0; i < 5; i++) {
        if (i == 3) {
            break;
        }
        std::cout << "Count: " << i << std::endl;
    }

    return 0;
}
```
```