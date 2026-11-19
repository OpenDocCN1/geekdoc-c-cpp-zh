Listing 3.5 gives a program that checks whether a number is divisible by 2 and 3, by 2 or 3, and by 2 or 3 but not both:

# LISTING 3.5 TestBooleanOperators.cpp

```
```cpp
#include <iostream>
using namespace std;

int main()
{
   int number;

   cout << "Enter an integer: ";
   cin >> number;

   if (number % 2 == 0 && number % 3 == 0)
      cout << number << " is divisible by 2 and 3." << endl;

   if (number % 2 == 0 || number % 3 == 0)
      cout << number << " is divisible by 2 or 3." << endl;

   if ((number % 2 == 0 || number % 3 == 0) &&
       !(number % 2 == 0 && number % 3 == 0))
      cout << number << " divisible by 2 or 3, but not both." << endl;

   return 0;
}
```
```

Enter an integer: 4
4 is divisible by 2 or 3.
4 is divisible by 2 or 3, but not both.

Enter an integer: 18
18 is divisible by 2 and 3
18 is divisible by 2 or 3.

(number % 2 == 0 && number % 3 == 0) (line 10) checks whether the number is divisible by 2 and 3. (number % 2 == 0 || number % 3 == 0) (line 13) checks whether the number is divisible by 2 or 3. So, the Boolean expression on lines 16–17

((number % 2 == 0 || number % 3 == 0) && !(number % 2 == 0 && number % 3 == 0))

checks whether the number is divisible by 2 or 3 but not both.

**Caution**
In mathematics, the expression
1 <= numberOfDaysInAMonth <= 31
is correct. However, it is incorrect in C++, because 1 <= numberOfDaysInAMonth is evaluated to a bool value, and then a bool value (1 for true and 0 for