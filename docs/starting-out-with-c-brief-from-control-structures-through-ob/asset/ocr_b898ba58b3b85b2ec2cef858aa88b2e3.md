# Contents of PassFailActivity.h

```
1 #ifndef PASSFAILACTIVITY_H
2 #define PASSFAILACTIVITY_H
3 
4 #include "GradedActivity.h"
5 
6 class PassFailActivity : public GradedActivity
7 {
8 protected:
9 double minPassingScore; // Minimum passing score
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
27 virtual char getLetterGrade() const;
28 };
```

The only change we have made to this class is to declare getLetterGrade as virtual in line 26. Program 15-10 is identical to Program 15-9, except it uses the corrected version of the GradedActivity and PassFailActivity classes. This file is also stored in the student source code folder Chapter 15\GradedActivity Version 3.

# Program 15-10

```
1 #include <iostream>
2 #include <iomanip>
3 #include "PassFailActivity.h"
4 using namespace std;
5 
6 // Function prototype
7 void displayGrade(const GradedActivity &);
8 
9 int main()
10 {
11 // Create a PassFailActivity object. Minimum passing
12 // score is 70.
13 PassFailActivity test(70);
```