```
int x1, x2, y1, y2;
float dist;
x1 = 4;
y1 = 4;
x2 = 6;
y2 = 10;

dist = sqrt(pow(x2 - x1, 2) + pow(y2 - y1, 2));
cout << dist;
```

Your final answer after the calculation is executed is roughly 6.3423555. Without the help of the advanced arithmetic operations, getting to this result would be a difficult, long, drawn-out process. `pow` and `sqrt` are handy functions that make life easier, all with the help of the `<cmath>` library.

# 17.1.3  Modulo

The modulo operator (the percent sign: %) finds the remainder, or what was left over from division. This program uses the *modulo operator* to find all prime numbers (all the numbers that never have a remainder of 0 when divided by every number except 1 and itself) that can be held by an `int`.

```
#include <iostream>
using namespace std;
int main()
{
    int divby, remainder;
    for(int test = 1; test < 2147483647; test++)
    {
        bool isprime = true;
        for(divby = 2; divby < test; divby++)
        {
            // Store the remainder of testprime/divby
            remainder = test % divby;
            if(remainder == 0) // If the number is not prime
            {
                isprime = false;
                break; // Leave the for loop
            }
        }
        if (isprime) // If it passes the test, it is prime.
            cout << " " << testprime; // Print the prime
    }
    return 0;
}
```