```
#include <stdarg.h>

void exampleFunction(int num, ...) {
    va_list args;
    va_start(args, num);
    // ...
    va_end(args);
}
```

va_end(args); is used at the end of the function to release any resources associated with the variable argument list.

Now, let's explore a practical example to illustrate the flexibility of functions with variable arguments. Consider a function that calculates the average of a variable number of values:

```
#include <stdio.h>
#include <stdarg.h>

double calculateAverage(int num, ...) {
    va_list args;
    va_start(args, num);

    double sum = 0.0;
    for (int i = 0; i < num; ++i) {
        sum += va_arg(args, double);
    }

    va_end(args);

    return sum / num;
}

int main() {
    double avg1 = calculateAverage(3, 2.0, 4.5, 7.2);
    double avg2 = calculateAverage(5, 1.0, 2.0, 3.0, 4.0, 5.0);

    printf("Average 1: %f\n", avg1);
    printf("Average 2: %f\n", avg2);
}
```