# Program 19

```
// This program shows variable initialization.
#include <iostream>
using namespace std;

int main()
{
   int month = 2, days = 28;

   cout << "Month " << month << " has " << days << " days.\n";
   return 0;
}
```

# Program Output

Month 2 has 28 days.

As you can see, this simplifies the program and reduces the number of statements that must be typed by the programmer. Here are examples of other definition statements that perform initialization.

```
double interestRate = 12.9;
char stockCode = 'D';
long customerNum = 459L;
```

Of course, there are always variations on a theme. C++ allows you to define several variables and only initialize some of them. Here is an example of such a definition:

```
int flightNum = 89, travelTime, departure = 10, distance;
```

The variable flightNum is initialized to 89 and departure is initialized to 10. The variables travelTime and distance remain uninitialized.

# Declaring Variables With the auto Key Word

C++ 11 introduces an alternative way to define variables, using the auto key word and an initialization value. Here is an example:

```
auto amount = 100;
```

Notice that this statement uses the word auto instead of a data type. The auto key word tells the compiler to determine the variable's data type from the initialization value. In this example the initialization value, 100, is an int, so amount will be an int variable. Here are other examples:

```
auto interestRate = 12.0;
auto stockCode = 'D';
auto customerNum = 459L;
```

In this code, the interestRate variable will be a double because the initialization value, 12.0, is a double. The stockCode variable will be a char because the initialization value, 'D', is a char. The customerNum variable will be a long because the initialization value, 459L, is a long.