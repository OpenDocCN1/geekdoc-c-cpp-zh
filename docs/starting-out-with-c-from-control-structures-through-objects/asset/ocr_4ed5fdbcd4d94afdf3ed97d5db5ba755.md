# The ! Operator

The ! operator performs a logical NOT operation. It takes an operand and reverses its truth or falsehood. In other words, if the expression is true, the ! operator returns false, and if the expression is false, it returns true. Here is an if statement using the ! operator:

```
if ( ! (temperature > 100))
    cout << "You are below the maximum temperature.\n";
```

First, the expression (temperature > 100) is tested to be true or false. Then the ! operator is applied to that value. If the expression (temperature > 100) is true, the ! operator returns false. If it is false, the ! operator returns true. In the example, it is equivalent to asking “is the temperature not greater than 100?”

Table 4-9 shows a truth table for the ! operator.

| Expression | Value of the Expression |
| :--- | :--- |
| !true | false (0) |
| !false | true (1) |

Program 4-17 performs the same task as Program 4-16. The if statement, however, uses the ! operator to determine if the user does not make at least $35,000 or has not been on the job more than five years.

# Program 4-17

```
1 // This program demonstrates the logical ! operator.
2
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8     // Constants for minimum income and years
9     const double MIN_INCOME = 35000.0;
10     const int MIN_YEARS = 5;
11
12     double income; // Annual income
13     int years; // Years at the current job
14
15     // Get the annual income
16     cout << "What is your annual income? ";
17     cin >> income;
18
19     // Get the number of years at the current job.
20     cout << "How many years have you worked at "
21         << "your current job? ";
22     cin >> years;
```