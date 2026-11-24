```
else
 max = b;
 return max;
}
```

18. Using a reference parameter in a value-returning function makes which kind of programming error more likely?

# Programming Warm-Up Exercises

+   1. The following program is written in a very poor style that uses global variables instead of parameters and arguments, resulting in unwanted side effects. Rewrite it using good style.

```
#include <iostream>
using namespace std;
int Power( );
int pow;
int x;
int result;
int main( )
{
   cout << "Enter power: ";
   cin >> pow;
   cout << "Enter value to be raised to power: ";
   cin >> x;
   cout << Power(x, pow);
}

int Power( )
{
   result = 1;
   while (pow > 0)
   {
      result = result * x;
      pow--;
   }
   return result;
}
```

+   2. Write the heading for a bool function Equals that has two value float parameters, x and y.

+   3. Write the function prototype for the function in Exercise 2.

+   4. Write a body for the function in Exercise 2 that compares x and y, returning true if their difference is less than 0.00000001, and false otherwise.

+   5. Write the heading and function prototype for a float function called ConeVolume that takes two value float parameters, radius and height.

+   6. Write the body for the function heading in Exercise 5. The body computes the volume of a cone using the following formula:

1/3 × pi × radius² × height