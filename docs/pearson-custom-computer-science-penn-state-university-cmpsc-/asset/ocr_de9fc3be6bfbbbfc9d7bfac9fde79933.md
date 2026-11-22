```
do
{
    cout << "Enter a number: ";
    cin >> num1;
    cout << "Enter another number: ";
    cin >> num2;
    cout << "Their sum is " << (num1 + num2) << endl;
    cout << "Do you want to do this again?\n";
    cout << "1 = yes, 0 = no\n";
    cin >> choice;
} while (choice == 1)
}
return 0;
}
```

```
70. // This program displays the sum of the numbers 1-100.
#include <iostream>
using namespace std;

int main()
{
    int count = 1, total;

    while (count <= 100)
        total += count;

    cout << "The sum of the numbers 1-100 is ";
    cout << total << endl;
    return 0;
}
```

# Programming Challenges

Visit www.myprogramminglab.com to complete many of these Programming Challenges online and get instant feedback.

+   1. Sum of Numbers
+   Write a program that asks the user for a positive integer value. The program should use a loop to get the sum of all the integers from 1 up to the number entered. For example, if the user enters 50, the loop will find the sum of 1, 2, 3, 4, ... 50.
+   Input Validation: Do not accept a negative starting number.

+   2. Characters for the ASCII Codes
+   Write a program that uses a loop to display the characters for the ASCII codes 0 through 127. Display 16 characters on each line.

+   3. Ocean Levels
+   Assuming the ocean's level is currently rising at about 1.5 millimeters per year, write a program that displays a table showing the number of millimeters that the ocean will have risen each year for the next 25 years.

+   4. Calories Burned
+   Running on a particular treadmill you burn 3.6 calories per minute. Write a program that uses a loop to display the number of calories burned after 5, 10, 15, 20, 25, and 30 minutes.

+   5. Membership Fees Increase
+   A country club, which currently charges $2,500 per year for membership, has announced it will increase its membership fee by 4% each year for the next six years. Write a program that uses a loop to display the projected rates for the next six years.

![](bbox=[0.07, 0.81, 0.15, 0.9])