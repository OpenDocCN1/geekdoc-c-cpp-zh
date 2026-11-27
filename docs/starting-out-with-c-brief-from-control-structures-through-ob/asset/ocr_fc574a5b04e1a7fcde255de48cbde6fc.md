```
GradedActivity test(88.0); // The score is 88
displayGrade(test); // Pass test to displayGrade
```

This code will produce the following output:

The activity's numeric score is 88.0
The activity's letter grade is B

Recall that the GradedActivity class is also the base class for the FinalExam class. Because of the "is-a" relationship between a base class and a derived class, an object of the FinalExam class is not just a FinalExam object. It is also a GradedActivity object. (A final exam is a graded activity.) Because of this relationship, we can also pass a FinalExam object to the displayGrade function. For example, look at the following code:

```
// There are 100 questions. The student missed 25.
FinalExam test2(100, 25);
displayGrade(test2);
```

This code will produce the following output:

The activity's numeric score is 75.0
The activity's letter grade is C

Because the parameter in the displayGrade function is a GradedActivity reference variable, it can reference any object that is derived from GradedActivity. A problem can occur with this type of code, however, when redefined member functions are involved. For example, recall that the PassFailActivity class is derived from the GradedActivity class. The PassFailActivity class redefines the getLetterGrade function. Although we can pass a PassFailActivity object as an argument to the displayGrade function, we will not get the results we wish. This is demonstrated in Program 15-9. (This file is stored in the Student Source Code Folder Chapter 15\\PassFailActivity.)

```
#include <iostream>
#include <iomanip>
#include "PassFailActivity.h"
using namespace std;

// Function prototype
void displayGrade(const GradedActivity &);

int main()
{
   // Create a PassFailActivity object. Minimum passing
   // score is 70.
   PassFailActivity test(70);

   // Set the score to 72.
   test.setScore(72);

   // Display the object's grade data. The letter grade
   // should be 'P'. What will be displayed?
   displayGrade(test);

   return 0;
}
```