# The ! Operator

The ! operator performs a logical NOT operation. It takes an operand and reverses its truth or falsehood. In other words, if the expression is true, the ! operator returns false, and if the expression is false, it returns true. Here is an if statement using the ! operator:

```
if (!(temperature > 100))
    cout << "You are below the maximum temperature.\n";
```

First, the expression (temperature > 100) is tested to be true or false. Then the ! operator is applied to that value. If the expression (temperature > 100) is true, the ! operator returns false. If it is false, the ! operator returns true. In the example, it is equivalent to asking “is the temperature not greater than 100?”

Table 4-9 shows a truth table for the ! operator.

| Expression | Value of the Expression |
|---|---|
| true | false (0) |
| !false | true (1) |

Program 4-18 performs the same task as Program 4-17. The if statement, however, uses the ! operator to determine if the user does *not* make at least $35,000 or has not been on the job more than five years.

# Program 4-18

```
1 // This program asks the user for his or her annual income and
2 // the number years the user has been employed at the current
3 // job. The ! operator reverses the logic of the expression
4 // in the if/else statement.
5 #include <iostream>
6 using namespace std;
7
8 int main()
9 {
10     double income; // Annual income
11     int years; // Years at the current job
12
13     // Get the annual income
14     cout << "What is your annual income? ";
15     cin >> income;
16
17     // Get the number of years at the current job.
18     cout << "How many years have you worked at "
19     << "your current job? ";
20     cin >> years;
21
22     // Determine the user's loan qualifications.
```