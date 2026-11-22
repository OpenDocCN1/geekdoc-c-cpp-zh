11. Enter a positive integer> 12
12 10 8 6 4 2
Enter a positive integer> 9
8 6 4 2
Enter a positive integer> 3
2

The code displays all the even numbers separated by spaces that are less than or equal to the integer entered by the user.

# Review Questions

+   1. In what ways are the initialization, repetition test, and update steps alike for a sentinel-controlled loop and an endfile-controlled loop? How are they different?

+   2. Write a program that computes and displays the product of a collection of even numbers entered interactively until a sentinel value of 99 is entered.

+   3. Hand trace the program that follows given the following data:

4 2 8 4 1 4 2 9 9 3 3 1 -22 10 8 2 3 3 4 5

```
#include <stdio.h>
#define SPECIAL_SLOPE 0.0

int
main(void)
{
    double slope, y2, y1, x2, x1;

    printf("Enter 4 numbers separated by spaces.");
    printf("\\nThe last two numbers cannot be the ");
    printf("same, but\\nthe program terminates if ");
    printf("the first two are.\\n");
    printf("\\nEnter the first two numbers.");
    printf("\\nEnter four numbers. ");
    scanf("%lf%lf%lf", &y2, &y1, &x2, &x1);

    for (slope = (y2 - y1) / (x2 - x1);
         slope == SPECIAL_SLOPE;
         slope = (y2 - y1) / (x2 - x1)) {
        printf("Slope is %5.2f.\\n", slope);
        printf("\\nEnter four more numbers. ");
        scanf("%lf%lf%lf%lf", &y2, &y1, &x2, &x1);
    }
    return (0);
}
```

+   4. Rewrite the program in Review Question 3 so that it uses a while loop.