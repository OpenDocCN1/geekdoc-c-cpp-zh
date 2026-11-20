
```cpp
#include <iostream>
int main()
{
    bool a = true;
    bool b = true;
    if (a && b)
    {
        std::cout << "The entire condition is true.";
    }
    else
    {
        std::cout << "The entire condition is false.";
    }
}
```

The next operator is ||, which is a logical OR operator. The result of a logical OR expression is always true except when both operands are false. Example:

```cpp
#include <iostream>
int main()
{
    bool a = false;
    bool b = false;
    if (a || b)
    {
        std::cout << "The entire condition is true.";
    }
    else
    {
        std::cout << "The entire condition is false.";
    }
}
```

The next logical operator is the negation operator represented by a !. It negates the value of its only right-hand-side operand. It turns the value of true to false and vice-versa. Example:

```cpp
#include <iostream>

int main()
{
    bool a = true;
    if (!a)
    {
        std::cout << "The condition is true.";
    }
}
```

## CHAPTER 16 STATEMENTS

```cpp
else
{
    std::cout << "The condition is false.";
}
}
```

### 16.1.3.1 Comparison operators

Comparison operators allow us to compare the values of operands. Comparison operators are less than <, less than or equal to <=, greater than >, greater than or equal to >=, equal to ==, not equal to !=.

We can use the equality operator == to check if the values of operands are equal:

```cpp
#include <iostream>

int main()
{
    int x = 5;
    if (x == 5)
    {
        std::cout << "The value of x is equal to 5.";
    }
}
```

Use-case for other comparison operators:

```cpp
#include <iostream>
int main()
{
    int x = 10;
    if (x > 5)
    {
        std::cout << "The value of x is greater than 5.";
    }
}
```

```cpp
if (x >= 10)
{
    std::cout << "\nThe value of x is greater than or equal to 10.";
}
if (x != 20)
{
    std::cout << "\nThe value of x is not equal to 20.";
}
if (x == 20)
{
    std::cout << "\nThe value of x is equal to 20.";
}
}
```

Now, we can use both logical and comparison operators in the same condition:

```cpp
#include <iostream>
int main()
{
    int x = 10;
    if (x > 5 && x < 15)
    {
        std::cout << "The value of x is greater than 5 and less than 15.";
    }
}
```

```cpp
bool b = true;
if (x > 5 && b)
{
    std::cout << "\nThe value of x is greater than 5 and b is true.";
}
}
```

Any literal, object or an expression implicitly convertible to true or false can be used as a condition:

```cpp
#include <iostream>
int main()
{
    if (1) // literal 1 is convertible to true
    {
        std::cout << "The condition is true.";
    }
}
```

If we used an integer variable with a value other than 0, the result would be true:

```cpp
#include <iostream>
int main()
{
    int x = 10; // if x was 0, the condition would be false
    if (x)
    {
        std::cout << "The condition is true.";
    }
    else
    {
        std::cout << "The condition is false.";
    }
}
```

It is good practice to use the code blocks {} inside the if-statement branches, even if there is only one statement to be executed.

### 16.1.4 switch Statement

The switch statement is similar to having multiple if-statements. It checks the value of the condition (which must be integral or enum value) and, based on that value, executes the code inside one of a given set of case labels. If none of the case statements is equal to the condition, the code inside the default label is executed. General syntax:

```cpp
switch (condition)
{
case value1:
    statement(s);
    break;
case value2:
    statement(s);
    break;
default:
    statement(s);
    break;
}
```

A simple example that checks for the value of integer x and executes the appropriate case label:

```cpp
#include <iostream>
int main()
{
    int x = 3;
    switch (x)
    {
    case 1:
        std::cout << "The value of x is 1.";
        break;
    case 2:
        std::cout << "The value of x is 2.";
        break;
    case 3:
        std::cout << "The value of x is 3."; // this statement will be
        // executed
        break;
    default:
        std::cout << "The value is none of the above.";
        break;
    }
}
```

The break statement exits the switch statement. If there were no break statements, the code would fall-through to the next case statement and execute the code there regardless of the x value. We need to put breaks in all the case and default: switches.

### 16.2 Iteration Statements

If we need some code to execute multiple times, we use the iteration statements. Iteration statements are statements that execute some code in a loop. The code in the loop executes 0, 1, or multiple times, depending on the statement and the condition.

### 16.2.1 for Statement

the for-statement executes code in a loop. The execution depends on the condition. General syntax of the for-statement is: for (init_statement; condition; iteration_expression) { // execute some code }. A simple example:

```cpp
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

```cpp
#include <iostream>

int main()
{
    for (int i = 0; i < 20; i++)
    {
        std::cout << "The counter is: " << i << '\n';
    }
}
```

### 16.2.2 while Statement

The while-statement executes code until the condition becomes false. The syntax for the while-loop is:

```cpp
while (condition) { // execute some code }
```

As long as the condition is true, the while-loop will continue executing the code.

When the condition becomes false, the while loop terminates. Example:

```cpp
#include <iostream>
int main()
{
    int x = 0;
    while (x < 10)
    {
        std::cout << "The value of x is: " << x << '\n';
        x++;
    }
}
```

The code in this example executes ten times. After each iteration, the condition x < 10 is evaluated, and as long as it is equal to true, the code in the code block will keep executing. Once the condition becomes false, the while loop terminates. In this example, we increment the value of x in each iteration. And once it becomes 10, the loop terminates.

### 16.2.3 do Statement

The do-statement is similar to while-statement, but the condition comes after the body. The code inside the do-statement is guaranteed to execute at least once. The syntax is:

```cpp
do { // execute some code } while (condition);
```

If we used the previous example, the code would be:

```cpp
#include <iostream>
int main()
{
    int x = 0;
    do
    {
        std::cout << "The value of x is: " << x << '\n';
        x++;
    } while (x < 10);
}
```

The do-statement is rarely used and better avoided.
Please note that there is also an iteration statement called the range-for statement.
We will talk about it when we get to containers later on.

## CHAPTER 17

### Constants

When we want to have a read-only object or promise not to change the value of some object in the current scope, we make it a constant. C++ uses the const type qualifier to mark the object as a read-only. We say that our object is now immutable. To define an integer constant with a value of 5, for example, we would write:

```cpp
int main()
{
 const int n = 5;
 }
```

We can now use that constant in places such as an array size:

```cpp
int main()
{
 const int n = 5;
```
