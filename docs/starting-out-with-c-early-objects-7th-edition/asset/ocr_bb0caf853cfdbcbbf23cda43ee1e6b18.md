to find the hypotenuse of a right triangle. The program uses the following formula, taken from the Pythagorean theorem:

$c = \sqrt{a^2 + b^2}$

In the formula, c is the length of the hypotenuse, and a and b are the lengths of the other sides of the triangle.

# Program 3-30

```
// This program inputs the lengths of the two sides of a right
// triangle, then calculates and displays the length of the hypotenuse.
#include <iostream>
#include <cmath> // Needed to use the sqrt function
using namespace std;

int main()
{
   double a, b, c;

   // Get the length of the two sides.
   cout << "Enter the length of side a: ";
   cin >> a; // Enter the length of side b: 
   cin >> b;

   // Compute and display the length of the hypotenuse
   c = sqrt(pow(a, 2.0) + pow(b, 2.0));

   cout << "The length of the hypotenuse is "
        << c << endl;
   return 0;
}
```

```
Program Output with Example Input Shown in Bold
Enter the length of side a: 5.0[Enter]
Enter the length of side b: 12.0[Enter]
The length of the hypotenuse is 13
```

The following statement, taken from line 18 of Program 3-30, calculates the square root of the sum of the squares of the triangle's two sides:
c = sqrt(pow(a, 2.0) + pow(b, 2.0));