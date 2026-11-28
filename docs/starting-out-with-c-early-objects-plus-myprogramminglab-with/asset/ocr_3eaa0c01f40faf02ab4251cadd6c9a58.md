# Program 3-33

```
// This program demonstrates using random numbers when a
// "seed" is provided for the random number generator.
#include <iostream>
#include <cstdlib> // Header file needed to use srand and rand
using namespace std;

int main()
{
   unsigned seed; // Random generator seed

   // Get a "seed" value from the user
   cout << "Enter a seed value: ";
   cin >> seed;

   // Set the random generator seed before calling rand()
   srand(seed);

   // Now generate and print three random numbers
   cout << rand() << " " ;
   cout << rand() << " " ;
   cout << rand() << endl;

   return 0;
}
```

# Program Output with Example Input Shown in Bold

| Run 1: | Run 2: |
|---|---|
| Enter a seed value: 19[Enter] | Enter a seed value: 171[Enter] |
| 100 15331 209 | 597 10689 28587 |

As you can see from the Program 3-33 output, each time the program is run with a different seed, a different stream of random numbers is generated. However, if we run the program a third time using 19 or 171 as the seed again, we will get exactly the same numbers we did the first time.

> NOTE: The stream of random numbers generated on your computer system may be different.

Notice that on line 13 of Program 3-33 `cin` is used to get a value from the user for the random number generator seed. Another common practice for getting a seed value is to call the time function, which is part of the C++ standard library. This function returns the number of seconds that have elapsed since midnight, January 1, 1970, so it will provide a different seed value each time the program is run. Program 3-34 illustrates the use of the time function, which appears on line 13 of the program. Notice that when you call it, you must pass 0 as an argument. Notice also that Program 3-34 has a new header file, `ctime`, which is included on line 5. This header file is needed to use `time`.