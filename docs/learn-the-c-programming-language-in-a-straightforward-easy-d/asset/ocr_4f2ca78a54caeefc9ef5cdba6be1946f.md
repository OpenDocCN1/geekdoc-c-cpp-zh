The while-statement executes code until the condition becomes false. The syntax for the while-loop is:

```
while (condition) { // execute some code }
```

As long as the condition is true, the while-loop will continue executing the code.

When the condition becomes false, the while loop terminates. Example:

```
#include <iostream>
int main()
{
    int x = 0;
    while (x < 10)
}
```

# CHAPTER 16 STATEMENTS

```
{
    std::cout << "The value of x is: " << x << '\n';
    x++;
}
}
```

The code in this example executes ten times. After each iteration, the condition x < 10 is evaluated, and as long as it is equal to true, the code in the code block will keep executing. Once the condition becomes false, the while loop terminates. In this example, we increment the value of x in each iteration. And once it becomes 10, the loop terminates.

# 16.2.3 do Statement

The do-statement is similar to while-statement, but the condition comes after the body. The code inside the do-statement is guaranteed to execute at least once. The syntax is:

```
do { // execute some code } while (condition);
```

If we used the previous example, the code would be:

```
#include <iostream>
int main()
.
```