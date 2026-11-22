The first line of the statement starts with the word switch, followed by an integer expression inside parentheses. This can be either of the following:

+   - a variable of any of the integer data types (including char)
+   - an expression whose value is of any of the integer data types

On the next line is the beginning of a block containing several case statements. Each case statement is formatted in the following manner:

```
case ConstantExpression:
    // place one or more
    // statements here
```

After the word case is a constant expression (which must be of an integer type), followed by a colon. The constant expression may be an integer literal or an integer named constant. The case statement marks the beginning of a section of statements. The program branches to these statements if the value of the switch expression matches that of the case expression.

> WARNING! The expression of each case statement in the block must be unique.

> NOTE: The expression following the word case must be an integer literal or constant. It cannot be a variable, and it cannot be an expression such as x < 22 or n == 50.

An optional default section comes after all the case statements. The program branches to this section if none of the case expressions match the switch expression. So, it functions like a trailing else in an if/else if statement.

Program 23 shows how a simple switch statement works.

# Program 23

```
// The switch statement in this program tells the user something
// he or she already knows: the data just entered!
#include <iostream>
using namespace std;
int main()
{
    char choice;
    cout << "Enter A, B, or C: ";
    cin >> choice;
    switch (choice)
    {
        case 'A': cout << "You entered A.\n";
            break;
        case 'B': cout << "You entered B.\n";
            break;
        case 'C': cout << "You entered C.\n";
            break;
        default: cout << "You did not enter A, B, or C\n";
    }
    return 0;
}
```