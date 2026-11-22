# Using the Trailing else To Catch Errors

The trailing else clause, which appears at the end of the if/else if statement, is optional, but in many situations you will use it to catch errors. For example, Program 13 will assign a grade to any number that is entered as the test score, including negative numbers. If a negative test score is entered, however, the user has probably made a mistake. We can modify the code as shown in Program 14 so the trailing else clause catches any test score that is less then 0 and displays an error message.

# Program 14

```
// This program uses an if/else if statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
// #include <iostream>
using namespace std;

int main()
{
   // Constants for grade thresholds
   const int A_SCORE = 90,
              B_SCORE = 80,
              C_SCORE = 70,
              D_SCORE = 60;

   int testScore; // To hold a numeric test score

   // Get the numeric test score.
   cout << "Enter your numeric test score and I will\n"
        << "tell you the letter grade you earned: ";
   cin >> testScore;

   // Determine the letter grade.
   if (testScore >= A_SCORE)
      cout << "Your grade is A.\n";
   else if (testScore >= B_SCORE)
      cout << "Your grade is B.\n";
   else if (testScore >= C_SCORE)
      cout << "Your grade is C.\n";
   else if (testScore >= D_SCORE)
      cout << "Your grade is D.\n";
   else if (testScore >= 0)
      cout << "Your grade is F.\n";
   else
      cout << "Invalid test score.\n";

   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter your numeric test score and I will
tell you the letter grade you earned: -1 [Enter]
Invalid test score.