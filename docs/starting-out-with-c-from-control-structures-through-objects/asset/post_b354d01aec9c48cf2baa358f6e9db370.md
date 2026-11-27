
## Contents of GradedActivity.h (Version 3)

```
1 #ifndef GRADEDACTIVITY_H
2 #define GRADEDACTIVITY_H
3
4 // GradedActivity class declaration
5
6 class GradedActivity
7 {
8 protected:
9 double score; // To hold the numeric score
10 public:
11 // Default constructor
12 GradedActivity()
13 { score = 0.0; }
14
15 // Constructor
16 GradedActivity(double s)
17 { score = s; }
18
19 // Mutator function
20 void setScore(double s)
21 { score = s; }
22
23 // Accessor functions
24 double getScore() const
25 { return score; }
26
27 virtual char getLetterGrade() const;
28 };
29 #endif
```

The only change we have made to this class is to declare getLetterGrade as virtual in line 27. This tells the compiler not to bind calls to getLetterGrade with the function at compile time. Instead, calls to the function will be bound dynamically to the function at runtime.

When a member function is declared virtual in a base class, any redefined versions of the function that appear in derived classes automatically become virtual. So, it is not necessary to declare the getLetterGrade function in the PassFailActivity class as virtual. It is still a good idea to declare the function virtual in the PassFailActivity class for documentation purposes. A new version of the PassFailActivity class is shown here. This file is stored in the Student Source Code Folder Chapter 15\GradedActivity Version 3. The PassFailActivity.cpp file has not changed, so it is not shown again.

## Contents of PassFailActivity.h

```
1 #ifndef PASSFAILACTIVITY_H
2 #define PASSFAILACTIVITY_H
3 #include "GradedActivity.h"
4
5 class PassFailActivity : public GradedActivity
{
    protected:
        double minPassingScore; // Minimum passing score
    public:
        // Default constructor
        PassFailActivity() : GradedActivity()
        {
            minPassingScore = 0.0;
        }

        // Constructor
        PassFailActivity(double mps) : GradedActivity()
        {
            minPassingScore = mps;
        }

        // Mutator
        void setMinPassingScore(double mps)
        {
            minPassingScore = mps;
        }

        // Accessors
        double getMinPassingScore() const
        {
            return minPassingScore;
        }

        virtual char getLetterGrade() const;
};
#endif
```

The only change we have made to this class is to declare getLetterGrade as virtual in line 26. Program 15-11 is identical to Program 15-10, except it uses the corrected version of the GradedActivity and PassFailActivity classes. This file is also stored in the student source code folder Chapter 15\GradedActivity Version 3.

## Program 15-11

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

## Program 15-11 (continued)

```
23 //**********************************************************************
24 // The displayGrade function displays a GradedActivity object's *
25 // numeric score and letter grade. *
26 //**********************************************************************
27
28 void displayGrade(const GradedActivity &activity)
29 {
30     cout << setprecision(1) << fixed;
31     cout << " The activity's numeric score is "
32         << activity.getScore() << endl;
33     cout << " The activity's letter grade is "
34         << activity.getLetterGrade() << endl;
35 }
```

## Program Output

The activity's numeric score is 72.0
The activity's letter grade is P

Now that the getLetterGrade function is declared virtual, the program works properly. This type of behavior is known as polymorphism. The term polymorphism means the ability to take many forms. Program 15-12 demonstrates polymorphism by passing objects of the GradedActivity and PassFailExam classes to the displayGrade function. This file is stored in the Student Source Code Folder Chapter 15\GradedActivity Version 3.

## Program 15-12

```
1 #include <iostream>
2 #include <iomanip>
3 #include "PassFailExam.h"
4 using namespace std;
5
6 // Function prototype
7 void displayGrade(const GradedActivity &);
8
9 int main()
10 {
11     // Create a GradedActivity object. The score is 88.
12     GradedActivity test(88.0);
13
14     // Create a PassFailExam object. There are 100 questions,
15     // the student missed 25 of them, and the minimum passing
16     // score is 70.
17     PassFailExam test2(100, 25, 70.0);
18
19     // Display the grade data for both objects.
20     cout << " Test 1:\n";
21     displayGrade(test1); // GradedActivity object
22     cout << "\nTest 2:\n";
23 displayGrade(test2); // PassFailExam object
24 return 0;
25 }
26
27 //*************************************************************
28 // The displayGrade function displays a GradedActivity object's *
29 // numeric and letter grade. *
30 //*************************************************************
31
32 void displayGrade(const GradedActivity &activity)
33 {
34 cout << setprecision(1) << fixed;
35 cout << "The activity's numeric score is "
36 << activity.getScore() << endl;
37 cout << "The activity's letter grade is "
38 << activity.getLetterGrade() << endl;
39 }
```

## Program Output

Test 1:
The activity's numeric score is 88.0
The activity's letter grade is B

Test 2:
The activity's numeric score is 75.0
The activity's letter grade is P

## Polymorphism Requires References or Pointers

The displayGrade function in Programs 15-11 and 15-12 uses a GradedActivity reference variable as its parameter. When we call the function, we pass an object by reference. Polymorphic behavior is not possible when an object is passed by value, however. For example, suppose the displayGrade function had been written as shown here:

```
// Polymorphic behavior is not possible with this function.
void displayGrade(const GradedActivity activity)
{
cout << setprecision(1) << fixed;
cout << "The activity's numeric score is "
<< activity.getScore() << endl;
cout << "The activity's letter grade is "
<< activity.getLetterGrade() << endl;
}
```

In this version of the function the activity parameter is an object variable, not a reference variable. Suppose we call this version of the function with the following code:

```
// Create a GradedActivity object. The score is 88.
GradedActivity test1(88.0);

// Create a PassFailExam object. There are 100 questions,
// the student missed 25 of them, and the minimum passing
// score is 70.
PassFailExam test2(100, 25, 70.0);

// Display the grade data for both objects.
cout << "Test 1:\n";
displayGrade(test1); // Pass the GradedActivity object
cout << "\nTest 2:\n";
displayGrade(&test2); // Pass the PassFailExam object
```

This code will produce the following output:

Test 1:
The activity's numeric score is 88.0
The activity's letter grade is B

Test 2:
The activity's numeric score is 75.0
The activity's letter grade is C

Even though the getLetterGrade function is declared virtual, static binding still takes place because activity is not a reference variable or a pointer.

Alternatively we could have used a GradedActivity pointer in the displayGrade function, as shown in Program 15-13. This file is also stored in the Student Source Code Folder Chapter 15\GradedActivity Version 3.

```
#include <iostream>
#include <iomanip>
#include "PassFailExam.h"
using namespace std;

// Function prototype
void displayGrade(const GradedActivity *);

int main()
{
 // Create a GradedActivity object. The score is 88.
 GradedActivity test1(88.0);

 // Create a PassFailExam object. There are 100 questions,
 // the student missed 25 of them, and the minimum passing
 // score is 70.
 PassFailExam test2(100, 25, 70.0);

 // Display the grade data for both objects.
 cout << "Test 1:\n";
 displayGrade(&test1); // Address of the GradedActivity object
 cout << "\nTest 2:\n";
 displayGrade(&test2); // Address of the PassFailExam object
 return 0;
}

//***************************************************************
// The displayGrade function displays a GradedActivity object's *
// numeric score and letter grade. This version of the function *
// uses a GradedActivity pointer as its parameter. *
//***************************************************************
