# 3.5 MEASURING EXECUTION TIME AND CLOCK TICKS

Understanding the performance of your program is crucial in software development. It allows you to identify bottlenecks, optimize your code, and ensure that your program runs efficiently. In C, you can measure the execution time and clock ticks of a function using the `clock()` function and the `CLOCKS_PER_SEC` macro provided by the `time.h` library.

# Measuring Execution Time

The `clock()` function returns the processor time consumed by the program, which is the sum of the CPU time spent in user mode and kernel mode. The `CLOCKS_PER_SEC` macro gives the number of clock ticks per second. By dividing the processor time by `CLOCKS_PER_SEC`, you can get the execution time in seconds.

Here's an example of how to measure the execution time of a function:

```
C:
#include <stdio.h>
#include <time.h>

void some_function() {
    for (long int i = 0; i < 1000000000; i++); // Some time-consuming task
}

int main() {
    clock_t start, end;
    double cpu_time_used;

    start = clock();
```