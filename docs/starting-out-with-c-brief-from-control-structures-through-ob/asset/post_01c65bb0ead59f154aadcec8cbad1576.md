
class BaseClass
{
   public:
      void showMessage()
      { cout << "This is the Base class.\n"; }
};

class DerivedClass : public BaseClass
{
   public:
      void showMessage()
      { cout << "This is the Derived class.\n"; }
};

int main()
{
   BaseClass b;
   DerivedClass d;

   b.showMessage();
   d.showMessage();

   return 0;
}
```

**Program Output**
This is the Base class.
This is the Derived class.

In Program 15-7, a class named BaseClass is declared with a member function named showMessage. A class named DerivedClass is then declared, also with a showMessage member function. As their names imply, DerivedClass is derived from BaseClass. Two objects, b and d, are defined in function main. The object b is a BaseClass object and d is a DerivedClass object. When b is used to call the showMessage function, it is the BaseClass version that is executed. Likewise, when d is used to call showMessage, the DerivedClass version is used.

## 15.5 Class Hierarchies

**CONCEPT:** A base class can also be derived from another class.

Sometimes it is desirable to establish a hierarchy of classes in which one class inherits from a second class, which in turn inherits from a third class, as illustrated by Figure 15-4. In some cases, the inheritance of classes goes on for many layers.

In Figure 15-4, ClassC inherits ClassB's members, including the ones that ClassB inherited from ClassA. Let's look at an example of such a chain of inheritance. Consider the following PassFailActivity class, which inherits from the GradedActivity class. The class is intended to determine a letter grade of 'P' for passing, or 'F' for failing. (This file is stored in the Student Source Code Folder Chapter 15\PassFailActivity.)

### Figure 15-4

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_923_0.png)

### Contents of PassFailActivity.h

```
1 #ifndef PASSFAILACTIVITY_H
2 #define PASSFAILACTIVITY_H
3
4 #include "GradedActivity.h"
5
6 class PassFailActivity : public GradedActivity
7 {
8 protected:
9 double minPassingScore; // Minimum passing score.
10 public:
11 // Default constructor
12 PassFailActivity() : GradedActivity()
13 { minPassingScore = 0.0; }
14
15 // Constructor
16 PassFailActivity(double mps) : GradedActivity()
17 { minPassingScore = mps; }
18
19 // Mutator
20 void setMinPassingScore(double mps)
21 { minPassingScore = mps; }
22
23 // Accessors
24 double getMinPassingScore() const
25 { return minPassingScore; }
26
27 char getLetterGrade() const;
28 };
29 #endif
```

The PassFailActivity class has a private member variable named minPassingScore. This variable holds the minimum passing score for an activity. The default constructor, in lines 11 through 12, sets minPassingScore to 0.0. An overloaded constructor in lines 15 through 16 accepts a double argument that is the minimum passing grade for the activity. This value is stored in the minPassingScore variable. The getLetterGrade member function is defined in the following PassFailActivity.cpp file. (This file is also stored in the Student Source Code Folder Chapter 15\PassFailActivity.)

### Contents of PassFailActivity.cpp

```
1 #include "PassFailActivity.h"
2
3 //**************
4 // Member function PassFailActivity::getLetterGrade *
5 // This function returns 'P' if the score is passing, *
6 // otherwise it returns 'F'. *
7 //**************
8
9 char PassFailActivity::getLetterGrade() const
10 {
11   char letterGrade;
12
13   if (score >= minPassingScore)
14     letterGrade = 'P';
15   else
16     letterGrade = 'F';
17
18   return letterGrade;
19 }
```

This getLetterGrade member function redefines the getLetterGrade member function of GradedActivity class. This version of the function returns a grade of 'P' if the numeric score is greater than or equal to minPassingScore. Otherwise, the function returns a grade of 'F'.

The PassFailActivity class represents the general characteristics of a student's pass-or-fail activity. There might be numerous types of pass-or-fail activities, however. Suppose we need a more specialized class, such as one that determines a student's grade from a pass-or-fail exam. The following PassFailExam class is an example. This class is derived from the PassFailActivity class. It inherits all of the members of PassFailActivity, including the ones that PassFailActivity inherits from GradedActivity. The PassFailExam class calculates the number of points that each question on the exam is worth, as well as the student's numeric score. (These files are stored in the Student Source Code Folder Chapter 15\PassFailActivity.)

### Contents of PassFailExam.h

```
1 #ifndef PASSFAILEXAM_H
2 #define PASSFAILEXAM_H
3
4 #include "PassFailActivity.h"
5
6 class PassFailExam : public PassFailActivity
7 {
private:
   int numQuestions;          // Number of questions
   double pointsEach;         // Points for each question
   int numMissed;             // Number of questions missed
public:
   // Default constructor
   PassFailExam() : PassFailActivity()
   {
      numQuestions = 0;
      pointsEach = 0.0;
      numMissed = 0;
   }
   // Constructor
   PassFailExam(int questions, int missed, double mps) :
      PassFailActivity(mps)
   { set(questions, missed); }
   // Mutator function
   void set(int, int);        // Defined in PassFailExam.cpp
   // Accessor functions
   double getNumQuestions() const
   { return numQuestions; }
   double getPointsEach() const
   { return pointsEach; }
   int getNumMissed() const
   { return numMissed; }
};
#endif
```

### Contents of PassFailExam.cpp

```
#include "PassFailExam.h"

//***************************************************************
// set function                                                *
// The parameters are the number of questions and the          *
// number of questions missed.                                 *
//***************************************************************
void PassFailExam::set(int questions, int missed)
{
   double numericScore;        // To hold the numeric score

   // Set the number of questions and number missed.
   numQuestions = questions;
   numMissed = missed;

   // Calculate the points for each question.
   pointsEach = 100.0 / numQuestions;

   // Calculate the numeric score for this exam.
   numericScore = 100.0 - (missed * pointsEach);
   // Call the inherited setScore function to set
   // the numeric score.
   setScore(numericScore);
}
```

The PassFailExam class inherits all of the PassFailActivity class's members, including the ones that PassFailActivity inherited from GradedActivity. Because the public base class access specification is used, all of the protected members of PassFailActivity become protected members of PassFailExam, and all of the public members of PassFailActivity become public members of PassFailExam. Table 15-2 lists all of the member variables of the PassFailExam class, and Table 15-3 lists all the member functions. These include the members that were inherited from the base classes.

| Member Variable of the PassFailExam Class | Access | Inherited? |
| :--- | :--- | :--- |
| numQuestions | protected | No |
| pointsEach | protected | No |
| numMissed | protected | No |
| minPassingScore | protected | Yes, from PassFailActivity |
| score | protected | Yes, from PassFailActivity, which inherited it from GradedActivity |

| Member Function of the PassFailExam Class | Access | Inherited? |
| :--- | :--- | :--- |
| set | public | No |
| getNumQuestions | public | No |
| getPointsEach | public | No |
| getNumMissed | public | No |
| setMinPassingScore | public | Yes, from PassFailActivity |
| getMinPassingScore | public | Yes, from PassFailActivity |
| getLetterGrade | public | Yes, from PassFailActivity |
| setScore | public | Yes, from PassFailActivity, which inherited it from GradedActivity |
| getScore | public | Yes, from PassFailActivity, which inherited it from GradedActivity |

Program 15-8 demonstrates the PassFailExam class. This file is also stored in the student source code folder Chapter 15\PassFailActivity.
