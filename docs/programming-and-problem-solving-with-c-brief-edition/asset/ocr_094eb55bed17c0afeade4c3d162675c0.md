# SOFTWARE MAINTENANCE CASE STUDY: Precedence Error

PROBLEM: Numerous programming errors result from writing expressions that fail to take the precedence rules into account. For example, take a look at the following program, which is supposed to compute the radius of a circle from its circumference.

```
// *******************************************************
// This program computes the radius of a circle
// *******************************************************

#include <iostream>
using namespace std;

int main ()
{
   const double CIRCUMFERENCE = 10.0;
   double radius;
   radius = CIRCUMFERENCE / 2 * 3.14159265;
   cout << "The radius is " << radius;
   return 0;
}
```

The problem is that, given a circumference of 10, for which the radius is approximately 1.59, the program outputs 15.707963265. What's wrong? Because the circumference is stored as a constant, the only remaining potential source of error must be the expression that computes the radius.

We know that to get the radius from the circumference, we divide the circumference by 2 times pi, which is what the statement does. Or does it? Division and multiplication have the same precedence, so they are evaluated from left to right. The expression is really computing

```
radius = (circumference / 2) * 3.14159265;
```

In our test case, the application divides 10 by 2, giving 5, which is then multiplied by pi to get 15.707963265. What we really want is this:

```
radius = circumference / (2 * 3.14159265);
```

Whenever you face a debugging task, take the time first to narrow down your search for the bug by a process of elimination. Once you isolate the section of code that is the most likely source of the error, consider the common mistakes associated with those kinds of statements. Efficient debugging is not a hit-or-miss process. It takes careful thought and organization to zero in on a bug.