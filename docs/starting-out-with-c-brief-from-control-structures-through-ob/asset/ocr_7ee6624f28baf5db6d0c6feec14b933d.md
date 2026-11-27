> > NOTE: You place the virtual key word only in the function's declaration or prototype.
> > If the function is defined outside the class, you do not place the virtual key word in the function header.

The following code shows an updated version of the GradedActivity class, with the getLetterGrade function declared virtual. This file is stored in the Student Source Code Folder Chapter 15/GradedActivity Version 3. The GradedActivity.cpp file has not changed, so it is not shown again.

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
9    double score; // To hold the numeric score
10
11 public:
12    // Default constructor
13    GradedActivity()
14    { score = 0.0; }
15
16    // Constructor
17    GradedActivity(double s)
18    { score = s; }
19
20    // Mutator function
21    void setScore(double s)
22    { score = s; }
23
24    // Accessor functions
25    double getScore() const
26    { return score; }
27
28    virtual char getLetterGrade() const;
29 };
30 #endif
```

The only change we have made to this class is to declare getLetterGrade as virtual in line 27. This tells the compiler not to bind calls to getLetterGrade with the function at compile time. Instead, calls to the function will be bound dynamically to the function at runtime.

When a member function is declared virtual in a base class, any redefined versions of the function that appear in derived classes automatically become virtual. So, it is not necessary to declare the getLetterGrade function in the PassFailActivity class as virtual. It is still a good idea to declare the function virtual in the PassFailActivity class for documentation purposes. A new version of the PassFailActivity class is shown here. This file is stored in the Student Source Code Folder Chapter 15/GradedActivity Version 3. The PassFailActivity.cpp file has not changed, so it is not shown again.