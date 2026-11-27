statements instead of an if/else if statement.

# Program 4-8

```
// This program illustrates a boy that occurs when independent if/else
// statements are used to assign a letter grade to a numeric test score.
#include <iostream>
using namespace std;

int main()
{
    int testScore; // To hold a numeric test score
    char grade; // To hold a letter grade

    // Get the numeric score.
    cout << "Enter your numeric test score and I will tell you\n"
         << "the letter grade you earned: ";
    cin >> testScore;

    // Determine the letter grade. What grade will be assigned?
    if (testScore < 60)
        grade = 'F';
    if (testScore >= 60)
        grade = 'D';
    if (testScore >= 70)
        grade = 'C';
    if (testScore >= 80)
        grade = 'B';
    if (testScore >= 90)
        grade = 'A';

    // Display the letter grade.
    cout << "Your grade is " << grade << endl;
    return 0;
}
```

Program Output with Example Input Shown in Bold
Enter your numeric test score and I will tell you
the grade you earned: 40[Enter]
Your grade is A.

In Program 4-8, all of the if statements execute
because they are independent statements. In the
example output, testScore is assigned the value
40, yet the student receives an A. How is that
possible? When testScore's score is less than
60 the first if statement's expression is
assigned to grade. However, because the next if