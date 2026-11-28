# Program 10-19

```
// This program shows the donations made to the United Cause
// by the employees of CK Graphics, Inc. It displays
// the donations in order from lowest to highest
// and in the original order they were received.
#include <iostream>
#include "donlist.h"
using namespace std;

int main()
{
   double funds[] = {5, 100, 5, 25, 10,
                     5, 25, 5, 5, 100,
                     10, 15, 10, 5, 10 };
   DonationList ckGraphics(15, funds);
   cout << "The donations sorted in ascending order are:\n";
   ckGraphics.showSorted();
   cout << "The donations in their original order are:\n";
   ckGraphics.show();
   return 0;
}
```

# Program Output

The donations sorted in ascending order are:
5 5 5 5 5 5 10 10 10 10 15 25 25 100 100
The donations in their original order are:
5 100 5 25 10 5 25 5 5 100 10 15 10 5 10

When the ckGraphics object is defined, the value 15 is passed to the constructor's num parameter, and the funds array is passed to the gifts parameter. The showSorted member function is called to display the donation values in ascending order (by using the arrPtr array to display them), and the show member function is called to display the values in their original order.

# 10.14 Tying It All Together: Pardon Me, Do You Have the Time?

Professor Susan Gonzalez wants to have her students take some of their tests online and has asked you to write a program to administer the tests. For each student, the program must record the student's starting time, the student's answer for each question, and the student's ending time. Before you write the program, you want to make sure that you can write code to accurately capture a student's start and end time. You decide to write a short program that experiments with the C++ library functions for telling time.

C++ libraries provide a number of data types and functions that can be used to determine the current calendar time. By convention, many computers mark calendar time by the number of seconds that have elapsed since a point in time that has come to be known among computer scientists as the epoch. In case you want to know, the epoch is midnight January 1, 1970.