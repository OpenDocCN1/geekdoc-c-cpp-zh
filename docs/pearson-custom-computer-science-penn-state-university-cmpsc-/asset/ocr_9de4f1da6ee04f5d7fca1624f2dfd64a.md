# ## 3 Focus on Problem Solving and Program Design: The Recursive gcd Function

**CONCEPT:** The gcd function uses recursion to find the greatest common divisor (GCD) of two numbers.

Our next example of recursion is the calculation of the greatest common divisor, or GCD, of two numbers. Using Euclid's algorithm, the GCD of two positive integers, x and y, is:

+   gcd(x, y) = y; if y divides x evenly
+   gcd(y, remainder of x/y); otherwise

The definition above states that the GCD of x and y is y if x/y has no remainder. Otherwise, the answer is the GCD of y and the remainder of x/y. Program 5 shows the recursive C++ implementation:

```
Program 5

// This program demonstrates a recursive function to calculate
// the greatest common divisor (gcd) of two numbers.
#include <iostream>
using namespace std;

// Function prototype
int gcd(int, int);

int main()
{
   int num1, num2;

   // Get two numbers.
   cout << "Enter two integers: ";
   cin >> num1 >> num2;

   // Display the GCD of the numbers.
   cout << "The greatest common divisor of " << num1;
   cout << " and " << num2 << " is ";
   cout << gcd(num1, num2) << endl;
   return 0;
}

/****************************************************************
 * Definition of gcd. This function uses recursion to           *
 * calculate the greatest common divisor of two integers,       *
 * passed into the parameters x and y.                          *
 ****************************************************************/
int gcd(int x, int y)
```