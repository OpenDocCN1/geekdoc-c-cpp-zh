# Contents of GradedActivity.h (Version 3)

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

# Contents of PassFailActivity.h

```
1 #ifndef PASSFAILACTIVITY_H
2 #define PASSFAILACTIVITY_H
3 #include "GradedActivity.h"
4
5 class PassFailActivity : public GradedActivity
```