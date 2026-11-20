the for-statement executes code in a loop. The execution depends on the condition. General syntax of the for-statement is: for (init_statement; condition; iteration_expression) { // execute some code }. A simple example:

```
#include <iostream>

int main()
{
    for (int i = 0; i < 10; i++)
    {
        std::cout << "The counter is: " << i << '\n';
    }
}
```

This example executes the code inside the for loop ten times. The init_statement is int i = 0; We initialize the counter to 0. The condition is: i < 10; and the iteration_expression is i++; A simple explanation: Initialize counter to 0, check if the counter is less than 10, execute the std::cout << "The counter is: " << i << '\n'; statement inside the code-block and increment the counter i by 1. So, the code inside the code block will continue executing as long as the i < 10 condition is true. Once the counter becomes 10, the condition is no longer true, and the for-loop terminates. If we wanted something to execute 20 times, we would set a different condition:

```
#include <iostream>

int main()
{
    for (int i = 0; i < 20; i++)
    {
        std::cout << "The counter is: " << i << '\n';
    }
}
```

# 16.2.2 while Statement