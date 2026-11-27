```
33 int getNumMissed() const
34 { return numMissed; }
35 };
36 #endif
```

# Contents of FinalExam.cpp (Version 2)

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
11 double numericScore; // To hold the numeric score
12
13 // Set the number of questions and number missed.
14 numQuestions = questions;
15 numMissed = missed;
16
17 // Calculate the points for each question.
18 pointsEach = 100.0 / numQuestions;
19
20 // Calculate the numeric score for this exam.
21 numericScore = 100.0 - (missed * pointsEach);
22
23 // Call the inherited setScore function to set
24 // the numeric score.
25 setScore(numericScore);
26
27 // Call the adjustScore function to adjust
28 // the score.
29 adjustScore();
30 }
31
32 //********************************************************************
33 // Definition of Test::adjustScore. If score is within
34 // 0.5 points of the next whole point, it rounds the score up
35 // and recalculates the letter grade.
36 //********************************************************************
37
38 void FinalExam::adjustScore()
39 {
40 double fraction = score - static_cast<int>(score);
41
42 if (fraction >= 0.5)
43 {
44 // Adjust the score variable in the GradedActivity class.
45 score += (1.0 - fraction);
46 }
47 }
```