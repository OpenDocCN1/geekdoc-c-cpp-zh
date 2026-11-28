# Program 3-35 (with hand trace chart empty) (continued)

```
Program Output with Example Input Shown in Bold
Enter the first number: 10[Enter]
Enter the second number: 20[Enter]
Enter the third number: 30[Enter]
The average is 40
```

Notice that the program runs, but it displays an incorrect average. The correct average of 10, 20, and 30 is 20, not 40. To find the error we will hand trace the program.

To hand trace a program, you step through each statement, observe the operation that is taking place, and then record the contents of the variables after the statement executes. After the hand trace is complete, the chart will appear as follows. We have written question marks in the chart where we do not yet know the contents of a variable.

# Program 3-35 (with hand trace chart filled in)

```
// This program computes and displays the average of three numbers
// entered by the user. However, it contains a bug. Can you find it?
#include <iostream>
using namespace std;

int main()
{
    double num1, num2, num3, avg;

    cout << "Enter the first number: ";
    cin >> num1;
    cout << "Enter the second number: ";
    cin >> num2;
    cout << "Enter the third number: ";
    cin >> num3;
    avg = num1 + num2 + num3 / 3;
    cout << "The average is " << avg << endl;
    return 0;
}
```

| num1 | num2 | num3 | avg |
| :--- | :--- | :--- | :--- |
| ? | ? | ? | ? |
| | | | |
| ? | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | 30 | ? |
| 10 | 20 | 30 | 40 |
| 10 | 20 | 30 | 40 |

Do you see the error? By examining the statement on line 16 that computes the average, we find a mistake. The division operation takes place before the addition operations, so we must rewrite that statement as

```
avg = (num1 + num2 + num3) / 3;
```

Hand tracing is a simple process that focuses your attention on each statement in a program. Often this helps you locate errors that are not obvious.