

24. The ______ and ______ loops will not iterate at all if their test expressions are false to start with.

25. The ______ loop is ideal for situations that require a counter.

26. Inside the for loop’s parentheses, the first expression is the ______ , the second expression is the ______ , and the third expression is the ______ .

27. A loop that is inside another is called a(n) ______ ______ loop.

28. The ______ statement causes a loop to terminate immediately.

29. The ______ statement causes a loop to skip the remaining statements in the current iteration.

## Algorithm Workbench

- 30. Write a while loop that lets the user enter a number. The number should be multiplied by 10, and the result stored in the variable product. The loop should iterate as long as product contains a value less than 100.

- 31. Write a do-while loop that asks the user to enter two numbers. The numbers should be added and the sum displayed. The user should be asked if he or she wishes to perform the operation again. If so, the loop should repeat; otherwise it should terminate.

- 32. Write a for loop that displays the following set of numbers:
0, 10, 20, 30, 40, 50 . . . 1000

- 33. Write a loop that asks the user to enter a number. The loop should iterate 10 times and keep a running total of the numbers entered.

- 34. Write a nested loop that displays 10 rows of # characters. There should be 15 # characters in each row.

```cpp
35. Convert the following while loop to a do-while loop:
int x = 1;
while (x > 0)
{
    cout << "enter a number: ";
    cin >> x;
}
```

```cpp
36. Convert the following do-while loop to a while loop:
char sure;
do
{
    cout << "Are you sure you want to quit? ";
    cin >> sure;
} while (sure != 'Y' && sure != 'N');
```

```cpp
37. Convert the following while loop to a for loop:
int count = 0;
while (count < 50)
{
    cout << "count is " << count << endl;
    count++;
}
```

38. Convert the following `for` loop to a `while` loop:

```cpp
for (int x = 50; x > 0; x--)
{
    cout << x << " seconds to go.\n";
}
```

## True or False

- 39. T F The operand of the increment and decrement operators can be any valid mathematical expression.

- 40. T F The cout statement in the following program segment will display 5:
  ```cpp
  int x = 5;
  cout << x++;
  ```

- 41. T F The cout statement in the following program segment will display 5:
  ```cpp
  int x = 5;
  cout << ++x;
  ```

- 42. T F The while loop is a pretest loop.

- 43. T F The do-while loop is a pretest loop.

- 44. T F The for loop is a posttest loop.

- 45. T F It is not necessary to initialize counter variables.

- 46. T F All three of the for loop's expressions may be omitted.

- 47. T F One limitation of the for loop is that only one variable may be initialized in the initialization expression.

- 48. T F Variables may be defined inside the body of a loop.

- 49. T F A variable may be defined in the initialization expression of the for loop.

- 50. T F In a nested loop, the outer loop executes faster than the inner loop.

- 51. T F In a nested loop, the inner loop goes through all of its iterations for every single iteration of the outer loop.

- 52. T F To calculate the total number of iterations of a nested loop, add the number of iterations of all the loops.

- 53. T F The break statement causes a loop to stop the current iteration and begin the next one.

- 54. T F The continue statement causes a terminated loop to resume.

- 55. T F In a nested loop, the break statement only interrupts the loop it is placed in.

## Find the Errors

Each of the following programs has errors. Find as many as you can.

- 56. // Find the error in this program.
```cpp
#include <iostream>
using namespace std;

int main()
{
    int num1 = 0, num2 = 10, result;
    num1++;
    result = ++(num1 + num2);
    cout << num1 << " - " << num2 << " - " << result;
    return 0;
}
```

- 57. // This program adds two numbers entered by the user.
```cpp
#include <iostream>
using namespace std;

int main()
{
    int num1, num2;
    char again;

    while (again == 'y' || again == 'Y')
    {
        cout << "Enter a number: ";
        cin >> num1;
        cout << "Enter another number: ";
        cin >> num2;
        cout << "Their sum is << (num1 + num2) << endl;
        cout << "Do you want to do this again? ";
        cin >> again;
    }
    return 0;
}
```

- 58. // This program uses a loop to raise a number to a power.
```cpp
#include <iostream>
using namespace std;

int main()
{
    int num, bigNum, power, count;

    cout << "Enter an integer: ";
    cin >> num;
    cout << "What power do you want it raised to? ";
    cin >> power;
    bigNum = 1;
    while (count < power)
    {
        bigNum *= num;
        count++;
    }
    cout << "The result is << bigNum << endl;
    return 0;
}
```

- 59. // This program averages a set of numbers.
```cpp
#include <iostream>
using namespace std;

int main()
{
    int numCount, total;
    double average;

    cout << "How many numbers do you want to average? ";
    cin >> numCount;
    for (int count = 0; count < numCount; count++)
    {
        int num;
        cout << "Enter a number: ";
        cin >> num;
        total += num;
        count++;
    }
    average = total / numCount;
    cout << "The average is << average << endl;
    return 0;
}
```

- 60. // This program displays the sum of two numbers.
```cpp
#include <iostream>
using namespace std;

int main()
{
    int choice, num1, num2;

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
    } while (choice = 1)
    return 0;
}
```

- 61. // This program displays the sum of the numbers 1-100.
```cpp
#include <iostream>
using namespace std;

int main()
{
    int count = 1, total;

    while (count <= 100)
    {
        total += count;
        cout << "The sum of the numbers 1-100 is ";
        cout << total << endl;
        return 0;
    }
}
```

## Programming Challenges

- 1. Sum of Numbers

Write a program that asks the user for a positive integer value. The program should use a loop to get the sum of all the integers from 1 up to the number entered. For example, if the user enters 50, the loop will find the sum of 1, 2, 3, 4, ... 50.

Input Validation: Do not accept a negative starting number.

- 2. Characters for the ASCII Codes

Write a program that uses a loop to display the characters for the ASCII codes 0 through 127. Display 16 characters on each line.

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_316_0.png)

- 3. Ocean Levels

Assuming the ocean's level is currently rising at about 1.5 millimeters per year, write a program that displays a table showing the number of millimeters that the ocean will have risen each year for the next 25 years.

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_316_1.png)

- 4. Calories Burned

Running on a particular treadmill you burn 3.9 calories per minute. Write a program that uses a loop to display the number of calories burned after 10, 15, 20, 25, and 30 minutes.

- 5. Membership Fees Increase

A country club, which currently charges $2,500 per year for membership, has announced it will increase its membership fee by 4% each year for the next six years. Write a program that uses a loop to display the projected rates for the next six years.

- 6. Distance Traveled

The distance a vehicle travels can be calculated as follows:

distance = speed * time

For example, if a train travels 40 miles per hour for 3 hours, the distance traveled is 120 miles.

Write a program that asks the user for the speed of a vehicle (in miles per hour) and how many hours it has traveled. The program should then use a loop to display the distance the vehicle has traveled for each hour of that time period. Here is an example of the output:

| Hour | Distance Traveled |
|------|-------------------|
| 1 | 40 |
| 2 | 80 |
| 3 | 120 |

Input Validation: Do not accept a negative number for speed and do not accept any value less than 1 for time traveled.

