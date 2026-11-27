# 4.25 The following statements use conditional expressions. Rewrite each with an if/ else statement.

+   A) j = k > 90 ? 57 : 12;
+   B) factor = x >= 10 ? y * 22 : y * 35;
+   C) total += count == 1 ? sales : count * sales;
+   D) cout << ((num % 2) == 0 ? "Even\n" : "Odd\n");

# 4.26 What will the following program display?

```
#include <iostream>
using namespace std;

int main()
{
    const int UPPER = 8, LOWER = 2;
    int num1, num2, num3 = 12, num4 = 3;

    num1 = num3 < num4 ? UPPER : LOWER;
    num2 = num4 > UPPER ? num3 : LOWER;
    cout << num1 << " " << num2 << endl;

    return 0;
}
```

# 4.14 The switch Statement

CONCEPT: The switch statement lets the value of a variable or expression determine where the program will branch.

A branch occurs when one part of a program causes another part to execute. The if/else if statement allows your program to branch into one of several possible paths. It performs a series of tests (usually relational) and branches when one of these tests is true. The switch statement is a similar mechanism. It, however, tests the value of an integer expression and then uses that value to determine which set of statements to branch to. Here is the format of the switch statement:

```
switch (IntegerExpression)
{
    case ConstantExpression
        // place one or more
        // statements here

    case ConstantExpression
        // place one or more
        // statements here

    // case statements may be repeated as many
    // times as necessary

    default:
        // place one or more
        // statements here
}
```