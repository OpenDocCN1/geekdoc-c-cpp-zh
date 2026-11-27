```
32   int getNumMissed() const
33   {
34      return numMissed;
35   }
36  #endif
```

# Contents of FinalExam.cpp

```
1 #include "FinalExam.h"
2
3 //********************************************************************
4 // set function
5 // The parameters are the number of questions and the
6 // number of questions missed.
7 //********************************************************************
8
9 void FinalExam::set(int questions, int missed)
10 {
11    double numericScore; // To hold the numeric score
12
13   // Set the number of questions and number missed.
14   numQuestions = questions;
15   numMissed = missed;
16
17   // Calculate the points for each question.
18   pointsEach = 100.0 / numQuestions;
19
20   // Calculate the numeric score for this exam.
21   numericScore = 100.0 - (missed * pointsEach);
22
23   // Call the inherited setScore function to set
24   // the numeric score.
25   setScore(numericScore);
26 }
```

The only new notation in this code is in line 5 of the FinalExam.h file, which reads

```
class FinalExam : public GradedActivity
```

This line indicates the name of the class being declared and the name of the base class it is derived from. FinalExam is the name of the class being declared and GradedActivity is the name of the base class it inherits from.

![](bbox=[0.3, 0.73, 0.7, 0.8])

If we want to express the relationship between the two classes, we can say that a FinalExam is a GradedActivity.

The word public, which precedes the name of the base class in line 5 of the FinalExam.h file, is the base class access specification. It affects how the members of the base class are inherited by the derived class. When you create an object of a derived class, you can think