```
// This program demonstrates a recursive function
// to calculate the factorial of a number.
#include <iostream>
using namespace std;
// Function prototype
int factorial(int);
int main()
{
   int number;
   cout << "Enter an integer value and I will display\a";
   cout << "its factorial.\n";
   cin >> number;
   cout << "The factorial of " << number << " is ";
   cout << factorial(number) << endl;
   return 0;
}
// ****************************************************************
// Definition of factorial. A recursive function to *
// calculate the factorial of the parameter, num. *
// ****************************************************************
int factorial(int num)
{
   if (num == 0) // base case
      return 1;
   else
      return num * factorial(num - 1);
}
```

Program Output with Example Input
Enter an integer value and I will display
The factorial of 4 is 24

# 14.3 The Recursive gcd Function

CONCEPT: There is a recursive method for finding the greatest common divisor (gcd) of two numbers.

One example of recursion is the calculation of the greatest common divisor, or gcd, of two numbers. Using Euclid's algorithm, the gcd of two positive integers, x and y, is

```
gcd(x, y) = y
if y divides x with no remainder
otherwise
```