# Program 15-13

```
1 #include <iostream>
2 #include <iomanip>
3 #include "PassFailExam.h"
4 #include <string>
5 using namespace std;
6
7 // Function prototype
8 void displayGrade(const GradedActivity *);
9
10 int main()
11 {
12 // Constant for the size of an array.
13 const int NUM_TESTS = 4;
14
15 // tests is an array of GradedActivity pointers.
16 // Each element of tests is initialized with the
17 // address of a dynamically allocated object.
18 GradedActivity *tests[NUM_TESTS] =
19 { new GradedActivity(88.0),
20 new PassFailExam(100, 25, 70.0),
21 new GradedActivity(67.0),
22 new PassFailExam(50, 12, 60.0)
23 };
24
25 // Display the grade data for each element in the array.
26 for (int count = 0; count < NUM_TESTS; count++)
27 {
28 cout << "Test #" << (count + 1) << ": \n";
29 displayGrade(tests[count]);
30 cout << endl;
31 }
32
33 return 0;
34 }
35
36 /*******************************************************************
37 * The displayGrade function displays a GradedActivity object's *
38 * numeric score and letter grade. This version of the function *
39 * uses a GradedActivity pointer as its parameter. *
40 * *******************************************************************/
41 void displayGrade(const GradedActivity *activity)
42 {
43 cout << setprecision(1) << fixed;
44 cout << "The activity's numeric score is "
45 << activity->getScore() << endl;
46 cout << "The activity's letter grade is "
47 << activity->getLetterGrade() << endl;
```