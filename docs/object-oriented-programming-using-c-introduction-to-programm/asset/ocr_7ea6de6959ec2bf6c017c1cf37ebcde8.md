# CHAPTER FOUR

```
#include<iostream>
using namespace std;
int main()
{
    const int NUM_LOOPS = 5;
    int count = 0;
    while(count < NUM_LOOPS)
    {
        cout << "Hello!" << endl;
        ++count;
    }
    return 0;
}
```

Figure 4-2 Program that displays "Hello" five times

![](bbox=[0.02, 0.42, 0.65, 0.64])

Figure 4-3 Diagram of loop in Figure 4-2

In the program in Figure 4-2, after declaring a constant to hold the desired number of loops (5), a variable named count is declared and initialized to 0. This variable will count the number of iterations (repetitions) that the program has made through the loop. When the program enters the while loop, count is compared to NUM_LOOPS. Because count is 0 and NUM_LOOPS is 5, the Boolean expression is true, and the program executes the loop body (the code between the inner pair of curly braces). The loop body executes two tasks; it displays "Hello" and then adds 1 to count. In other words, the variable named count holds 1 after "Hello" has been displayed exactly one time.

At the end of the first execution of the while loop in Figure 4-2, count holds the value 1. The Boolean expression in the loop is tested again, and because 1 is less than 5, the loop body executes again. "Hello" is displayed a second time, and count becomes 2.