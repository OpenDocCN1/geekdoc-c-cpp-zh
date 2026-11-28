4.2 Indicate whether each of the following statements about relational expressions is correct or incorrect.
A) x <= y is the same as y > x.
B) x != y is the same as y >= x.
C) x >= y is the same as y <= x.

4.3 Answer the following questions with a yes or no.
A) If it is true that x > y and it is also true that x < z, does that mean y < z is true?
B) If it is true that x >= y and it is also true that z == x, does that mean that z == y is true?
C) If it is true that x != y and it is also true that x != z, does that mean that z != y is true?

4.4 What will the following program segment display?
int a = 0, b = 2, x = 4, y = 0;
cout << (a == b) << " " << (a != y) << " " << (b <= x) << " " << (y > a) << endl;

# 4.2 The if Statement

> CONCEPT: The if statement can cause other statements to execute only under certain conditions.

You might think of the statements in a procedural program as individual steps taken as you are walking down a road. To reach the destination, you must start at the beginning and take each step, one after the other, until you reach the destination. The programs you have written so far are like a “path” of execution for the program to follow.

# Figure 4-1

![](bbox=[0.2, 0.68, 0.35, 0.92])

```
// A program to calculate the area of a rectangle
#include <iostream>
using namespace std;
int main()
{
   int length, width, area;
   cout << "Enter the length of the rectangle: ";
   cin >> length;
   cout << "Enter the width of the rectangle: ";
   cin >> width;
   area = length * width;
   cout << "The area is: " << area << endl;
   return 0;
}
```