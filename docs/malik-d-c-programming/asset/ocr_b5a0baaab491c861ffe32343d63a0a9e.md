25. A variable must be declared before it can be used.

+   27. a. x *= 2;
+   b. x += y - 2;
+   c. sum += num;
+   d. z *= x + 2;
+   e. y /= x + 5;

```
a = (b++) + (+b);
c = 2 * a + +(++b);
b = 2 * (++c) - (a++);
```

| a | b | c |
|---|---|---|
| 9 | 7 | und |
| 9 | 8 | 26 |
| 10 | 45 | 27 |

31. The user input is shaded.

```
firstNum = 62
Enter three numbers: 35 10.5 27
The numbers you entered are 35, 10.5, and 27
z = 33
Enter grade: B
The letter that follows your grade is: C
```

```
#include <iostream>
#include <string>

using namespace std;

const double X = 13.45;
const int Y = 34;
const char BLANK = ' ';

int main()
{
    string firstName, lastName;
    int num;
    double salary;

    cout << "Enter first name: ";
    cin >> firstName;
    cout << endl;

    cout << "Enter last name: ";
    cin >> lastName;
    cout << endl;

    cout << "Enter a positive integer less than 70: ";
    cin >> num;
    cout << endl;
```