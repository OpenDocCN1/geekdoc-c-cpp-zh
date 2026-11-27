# Program 15-10 (continued)

```
// Set the score to 72.
test.setScore(72);
// Display the object's grade data. The letter grade
// should be 'P'. What will be displayed?
displayGrade(test);
return 0;
}
/**********************************************************************
 * The displayGrade function displays a GradedActivity object's *
 * numeric score and letter grade. *
 ***********************************************************************/
void displayGrade(const GradedActivity &activity)
{
   cout << setprecision(1) << fixed;
   cout << "The activity's numeric score is "
        << activity.getScore() << endl;
   cout << "The activity's letter grade is "
        << activity.getLetterGrade() << endl;
}
```

# Program Output

The activity's numeric score is 72.0
The activity's letter grade is P

Now that the getLetterGrade function is declared virtual, the program works properly. This type of behavior is known as polymorphism. The term *polymorphism* means the ability to take many forms. Program 15-11 demonstrates polymorphism by passing objects of the GradedActivity and PassFailExam classes to the displayGrade function. This file is stored in the Student Source Code Folder Chapter 15\GradedActivity Version 3.

# Program 15-11

```
#include <iostream>
#include <iomanip>
#include "PassFailExam.h"
using namespace std;
// Function prototype
void displayGrade(const GradedActivity &);
int main()
{
   // Create a GradedActivity object. The score is 88.
   GradedActivity test1(88.0);
```