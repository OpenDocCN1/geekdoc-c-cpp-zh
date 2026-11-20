Short-circuit evaluation (of a logical expression): A process in which the computer evaluates a logical expression from left to right and stops as soon as the final value of the expression is known.

# EXAMPLE 4-21

Consider the following expressions:

```
(age >= 21) || ((x = 5) //Line 1
(grade == 'A') && (x >= 7) //Line 2
```

For the expression in Line 1, suppose that the value of age is 25. Because (25 >= 21) is true and the logical operator used in the expression is ||, the expression evaluates to true. Due to short-circuit evaluation, the computer does not evaluate the expression (x = 5). Similarly, for the expression in Line 2, suppose that the value of grade is 'B'. Because ('B' == 'A') is false and the logical operator used in the expression is &&, the expression evaluates to false. The computer does not evaluate (x >= 7).

# Comparing Floating-Point Numbers for Equality: A Precaution

Comparison of floating-point numbers for equality may not behave as you would expect. For example, consider the following program:

```
#include <iostream>
#include <iomanip>
#include <cmath>

using namespace std;

int main()
{
   double x = 1.0;
   double y = 3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0;

   cout << fixed << showpoint << setprecision(17);

   cout << "3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0 = "
        << 3.0 / 7.0 + 2.0 / 7.0 + 2.0 / 7.0 << endl;

   cout << "x = " << x << endl;
   cout << "y = " << y << endl;

   if (x == y)
      cout << "x and y are the same." << endl;
```