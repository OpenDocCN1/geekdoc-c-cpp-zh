# FIGURE 2-10 Program to test the rand function

```
/* File: RandTest.cpp
 *
 * This program tests the random number generator in C++ and produces
 * the values used in the examples in the text.
 */

#include <iostream>
#include <iomanip>
#include <cstdlib>
using namespace std;

const int N_TRIALS = 10;

int main() {
    cout << "On this computer, RAND_MAX is " << RAND_MAX << endl;
    cout << "The first " << N_TRIALS << " calls to rand:" << endl;
    for (int i = 0; i < N_TRIALS; i++) {
        cout << setw(10) << rand() << endl;
    }
    return 0;
}
```

the value of `RAND_MAX` and then prints out the result of calling `rand` ten times. A sample run of this program looks like this:

![](bbox=[0.37, 0.51, 0.8, 0.68])

As you can see, the value of `rand` is always positive, and never larger than the value of `RAND_MAX`. The values, moreover, appear to jump around unpredictably within that range, which is exactly what you want from a pseudorandom process.

Given that the C++ libraries include a function for generating pseudorandom numbers, it is reasonable to ask why one would bother to develop a new interface to support this process. The answer, in part, is that the `rand` function itself does not