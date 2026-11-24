```
else
{
    cout << "Division by zero is not allowed." << endl;
    result = 9999;
}
```

If the value of divisor is 0, the computer both prints the error message and sets the value of result to 9999 before continuing with whatever statement follows the If statement.

Blocks can be used in both branches of an If-Then-Else, as shown in the following program.

```
//////////////////////////////////////////////////////////
// Division program
// Dividend and divisor are prompted for and read.
// If divisor is 0, division is not performed;
// otherwise, division is performed and result is printed.
//////////////////////////////////////////////////////////
#include <iostream>
using namespace std;

int main()
{
    int dividend;
    int divisor;
    int result;
    cout << "Enter dividend and divisor" << endl;
    cin >> dividend >> divisor;

    if (divisor != 0)
    {
        result = dividend / divisor;
        cout << "Result is " << result << endl;
    }
    else
    {
        cout << "Division by zero is not allowed." << endl;
        result = 9999;
    }
    return 0;
}
```

Here is an example that succeeds:

```
Enter dividend and divisor
200.5
5
Result is 40
```