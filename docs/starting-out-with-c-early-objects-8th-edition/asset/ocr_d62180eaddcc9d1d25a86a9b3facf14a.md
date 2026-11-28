This expression calls the pow function twice: once to calculate the square of a and again to calculate the square of b. These two squares are then added together, and the sum is sent to the sqrt function.

# Random Numbers

Some programs need to use randomly generated numbers. The C++ library has a function called rand() for this purpose. To use the rand() function, you must include the cstdlib header file in your program. The number returned by the function is a non-negative integer. Here is an example of how it is used.

```
randomNum = rand();
```

However, the numbers returned by the function are really pseudorandom. This means they have the appearance and properties of random numbers, but in reality are not random. They are actually generated with an algorithm. The algorithm needs a starting value, called a seed, to generate the numbers. If it is not given one, it will produce the same stream of numbers each time it is run. Program 3-32 illustrates this.

# Program 3-32

```
// This program demonstrates what happens in C++ if you
// try to generate random numbers without setting a "seed".
#include <iostream>
#include <cstdlib> // Header file needed to use rand
using namespace std;

int main()
{
   // Generate and print three random numbers
   cout << rand() << "   " ;
   cout << rand() << "   " ;
   cout << rand() << endl;

   return 0;
}
```

| Program Output from Run 1 | Program Output from Run 2 |
|---|---|
| 41 18467 6334 | 41 18467 6334 |

To get a different stream of random numbers each time you run the program, you must provide a seed for the random number generator to start with. In C++ this is done by calling the srand function. Program 3-33 illustrates this. Notice that the srand function is called on line 16 before rand is ever called, and that rand is only called once for the whole program.

Notice also that the variable created in line 9 to hold the seed is declared to be unsigned. As you may recall, this data type holds only non-negative integers. This is the data type the srand function expects to receive when it is called, so making the variable unsigned guarantees that no negative numbers will be sent to srand.