```
const int SECRET = 5

main ()
{
    int x, y, w, z;
    z = 9;

    if z > 10
        x = 12; y = 5, w = x + y + SECRET;
    else
        x = 12; y = 4, w = x + y + SECRET;

    cout << "w = " << w << endl;
}
```

32. Write the missing statements in the following program so that it prompts the user to input two numbers. If one of the numbers is 0 or negative, the program outputs that both numbers must be positive. If both the numbers are equal, it outputs the sum of the numbers; if the first number is less than or equal to 2 and both the numbers are not equal, it outputs the second number to the power of the first number; otherwise, it outputs the product of the numbers. (3)

```
#include <iostream>
//Include additional header files, if necessary
using namespace std;

int main()
{
    double firstNum, secondNum;

    cout << "Enter two nonzero numbers: ";
    cin >> firstNum >> secondNum;
    cout << endl;

    //Missing statements

    return 0;
}
```

33. Suppose that classStanding is a char variable, and gpa and dues are double variables. Write a switch expression that assigns the dues as follows: If classStanding is 'f', the dues are $150.00; if classStanding is 's' (if gpa is at least 3.75, the dues are $75.00; otherwise, dues are 120.00); if classStanding is 'j' (if gpa is at least 3.75, the dues are $50.00; otherwise, dues are $100.00); if classStanding is 'n' (if gpa is at least 3.75, the dues are $25.00; otherwise, dues are $75.00). (Note that the code 'f' stands for first-year students, the code 's' stands for second-year students, the code 'j' stands for juniors, and the code 'n' stands for seniors.) (3)