The set function is defined in FinalExam.cpp. It accepts two arguments: the number of questions on the exam, and the number of questions missed by the student. In lines 14 and 15 these values are assigned to the numQuestions and numMissed member variables. In line 18 the number of points for each question is calculated. In line 21 the numeric test score is calculated. In line 25, the last statement in the function reads:
setScore(numericScore);

This is a call to the setScore function. Although no setScore function appears in the FinalExam class, it is inherited from the GradedActivity class. Program 15-2 demonstrates the FinalExam class.

# Program 15-2

```
// This program demonstrates a base class and a derived class.
#include <iostream>
#include <iomanip>
#include "FinalExam.h"
using namespace std;

int main()
{
   int questions; // Number of questions on the exam
   int missed; // Number of questions missed by the student

   // Get the number of questions on the final exam.
   cout << "How many questions are on the final exam? ";
   cin >> questions;

   // Get the number of questions the student missed.
   cout << "How many questions did the student miss? ";
   cin >> missed;

   // Define a FinalExam object and initialize it with
   // the values entered.
   FinalExam test(questions, missed);

   // Display the test results.
   cout << setprecision(2);
   cout << "\nEach question counts " << test.getPointsEach()
        << " points.\n";
   cout << "The test score is " << test.getScore() << endl;
   cout << "The exam grade is " << test.getLetterGrade() << endl;

   return 0;
}
```

# Program Output with Example Input Shown in Bold

How many questions are on the final exam? **20** [Enter]
How many questions did the student miss? **3** [Enter]

Each question counts 5 points.
The exam score is 85
The exam grade is B