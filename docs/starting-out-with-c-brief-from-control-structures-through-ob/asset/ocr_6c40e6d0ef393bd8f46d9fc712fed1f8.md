# **Program 15-6** (continued)

```
int main()
{
   double numericScore; // To hold the numeric score
   double percentage; // To hold curve percentage

   // Define a CurvedActivity object.
   CurvedActivity exam;

   // Get the unadjusted score.
   cout << "Enter the student's raw numeric score: ";
   cin >> numericScore;

   // Get the curve percentage.
   cout << "Enter the curve percentage for this student: ";
   cin >> percentage;

   // Send the values to the exam object.
   exam.setPercentage(percentage);
   exam.setScore(numericScore);

   // Display the grade data.
   cout << fixed << setprecision(2);
   cout << "The raw score is "
        << exam.getRawScore() << endl;
   cout << "The curved score is "
        << exam.getScore() << endl;
   cout << "The curved grade is "
        << exam.getLetterGrade() << endl;

   return 0;
}
```

# Program Output with Example Input Shown in Bold

```
Enter the student's raw numeric score: 87 [Enter]
Enter the curve percentage for this student: 1.06 [Enter]
The raw score is 87.00
The curved score is 92.22
The curved grade is A
```

It is important to note that even though a derived class may redefine a function in the base class, objects that are defined of the base class type still call the base class version of the function. This is demonstrated in Program 15-7.

# **Program 15-7**

```
// This program demonstrates that when a derived class function
// overrides a base class function, objects of the base class
// still call the base class version of the function.
#include <iostream>
using namespace std;
```