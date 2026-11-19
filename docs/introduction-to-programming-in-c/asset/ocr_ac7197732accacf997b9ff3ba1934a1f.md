```
if (!(counter%2))
    continue;
    product *= counter;
}
cout << "The product of the positive odd integers less than "
     << counter << " is " << product << endl;
return 0;
}
```

The output displayed from running the program is

The product of the positive odd integers less than 10 is 945

This program takes the continue path for all of the values of counter that are even integers by taking the modulus to the base 2 of the current value of the variable counter.

If that value is 0, i.e., false, execution of the remainder of the scope is bypassed.

The following program illustrates the use of the break statement within the scope of a while statement. The program prompts the user to enter up to ten integer numbers. The conditional clause of the while loop is programmed to allow up to ten integers to be calculated. However, if the sum of the integers currently calculated is greater than 100, the break statement that is associated with the final if statement causes the termination of the loop. The execution proceeds immediately to the next statement following the scope terminator of the loop, which in this program is its final cout statement, where the sum and the count are displayed for the current program execution.

```
#include <iostream>
using namespace std;

int main ()
```