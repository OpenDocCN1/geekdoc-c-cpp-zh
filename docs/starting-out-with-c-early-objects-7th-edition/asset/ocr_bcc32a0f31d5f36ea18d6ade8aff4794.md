# Program 4-7

```
// This program uses an if/else if statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
#include <iostream>
using namespace std;

int main()
{
    int testScore; // Holds a numeric test score
    char grade; // Holds a letter grade

    // Get the numeric score.
    cout << "Enter your numeric test score and I will\n";
    cout << "tell you the letter grade you earned: ";
    cin >> testScore;

    // Determine the letter grade
    if (testScore > 89)
        grade = 'A';
    else if (testScore > 79)
        grade = 'B';
    else if (testScore > 69)
        grade = 'C';
    else if (testScore > 59)
        grade = 'D';
    else
        grade = 'F';

    // Display the letter grade.
    cout << "Your grade is " << grade << ".\n";
    return 0;
}
```

Program Output with Example Input Shown in Bold
Enter your numeric test score and I will
tell you the letter grade you earned: 88[Enter]
Your grade is B.

As with other forms of the if statement, braces are required in an if/else if whenever there is more than one statement in a conditionally executed block. Otherwise, only the statement immediately following the if is conditionally executed. Because each of the conditionally executed blocks of code in Program 4-7 contains only one statement, braces are not used.

The if/else if statement has a number of