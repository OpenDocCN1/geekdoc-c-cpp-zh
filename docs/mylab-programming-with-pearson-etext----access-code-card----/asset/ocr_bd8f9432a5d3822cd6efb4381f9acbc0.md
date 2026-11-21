initions of member functions setCourseName, getCourseName and displayMessage are identical to those in the earlier versions of class GradeBook.

```
```cpp
1 // Fig. 5.10: GradeBook.cpp
2 // Member-function definitions for class GradeBook that
3 // uses a switch statement to count A, B, C, D and F grades.
4 #include <iostream>
5 #include "GradeBook.h" // include definition of class GradeBook
6 using namespace std;
7
8 // constructor initializes courseName with string supplied as argument;
9 // initializes counter data members to 0
10 GradeBook::GradeBook( string name )
11 : aCount( 0 ), // initialize count of A grades to 0
12 bCount( 0 ), // initialize count of B grades to 0
13 cCount( 0 ), // initialize count of C grades to 0
14 dCount( 0 ), // initialize count of D grades to 0
15 fCount( 0 ) // initialize count of F grades to 0
16 {
17 setCourseName( name ); // set course name
18 } // end GradeBook constructor
19
20 // function to set the course name;
21 // limits name to 25 or fewer characters
22 void GradeBook::setCourseName( string name )
23 {
24 if ( name.size() <= 25 ) // if name has 25 or fewer characters
25 courseName = name; // store the course name in the object
26 else // if name is longer than 25 characters
27 { // set courseName to first 25 characters of parameter name
28 courseName = name.substr( 0, 25 ); // select first 25 characters
29 cerr << "Name \"" << name << "\" exceeds maximum length (25).\n"
30 << "Limiting courseName to first 25 characters.\n" << endl;
31 } // end if...else
32 } // end function setCourseName
33
34 // function to retrieve the course name
35 string GradeBook::getCourseName() const
36 {
37 return courseName;
38 } // end function getCourseName
39
40 // display a welcome message to the GradeBook user
41 void GradeBook::displayMessage() const
42 {
43 // this statement calls getCourseName to get the
44 // name of the course this GradeBook represents
45 cout << "Welcome to the grade book for\n" << getCourseName() << "!\n"
46 << endl;
47 } // end function displayMessage
48
49 // input arbitrary number of grades from user; update grade counter
50 void GradeBook::inputGrades()
```
```