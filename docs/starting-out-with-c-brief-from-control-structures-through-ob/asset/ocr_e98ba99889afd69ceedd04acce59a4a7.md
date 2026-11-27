You will notice there are no unsigned floating point data types. On all machines, variables of the float, double, and long double data types can store positive or negative numbers.

# Floating Point Literals

Floating point literals may be expressed in a variety of ways. As shown in Program 2-15, E notation is one method. When you are writing numbers that are extremely large or extremely small, this will probably be the easiest way. E notation numbers may be expressed with an upppercase E or a lowercase e. Notice that in the source code the literals were written as 1.495979E11 and 1.989E30, but the program printed them as 1.49598e+ 011 and 1.989e+30. The two sets of numbers are equivalent. (The plus sign in front of the exponent is also optional.) In Chapter 3 you will learn to control the way cout displays E notation numbers.

# Program 2-15

```
// This program uses floating point data types.
#include <iostream>
using namespace std;

int main()
{
    float distance;
    double mass;

    distance = 1.495979E11;
    mass = 1.989E30;
    cout << "The Sun is " << distance << " meters away.\n";
    cout << "The Sun\'s mass is " << mass << " kilograms.\n";
    return 0;
}
```

# Program Output

The Sun is 1.49598e+011 meters away.
The Sun's mass is 1.989e+30 kilograms.

You can also express floating-point literals in decimal notation. The literal 1.495979E11 could have been written as

```
149597900000.00
```

Obviously the E notation is more convenient for lengthy numbers, but for numbers like 47.39, decimal notation is preferable to 4.739E1.

All of the following floating-point literals are equivalent:

+   1.4959E11
+   1.4959E11
+   1.4959E+11
+   1.4959e+11
+   149590000000.00