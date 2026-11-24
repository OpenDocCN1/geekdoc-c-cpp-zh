# How continue statement works?

![](bbox=[0.195, 0.122, 0.755, 0.362])

# Example 36: continue statement

```
//Program to calculate the sum of numbers (10 numbers max)
//If a negative number is entered, it's not added to the result
#include <stdio.h>
int main() {
   int i;
   double number, sum = 0.0;
   for (i = 1; i <= 10; i++) {
      printf("Enter a n%d: ", i);
      scanf("%lf", &number);
      if (number < 0.0) {
         continue;
      }
      sum += number; // sum = sum + number;
   }
   printf("Sum = %.2lf", sum);
   return 0;
}
```

# OUTPUT

```
Enter n1: 1.1
```