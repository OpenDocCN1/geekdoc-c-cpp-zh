![](bbox=[0.24, 0.09, 0.54, 0.36])

# Prime Number Testing Example

A prime number is a number that is only divisible by 1 and itself. The standard method to test to see if a number is prime or not is to try dividing it by each number starting at 2, to see if there is any remainder or not. If any of these numbers divides evenly, meaning that it leaves no remainder, then the number is not prime.

In the following program, we will ask the user to enter a number and then determine whether it is prime or not. Once we find a number that divides evenly into the number our user has entered, there will be no further need to try other divisions.

```
#include <stdio.h>

int main() {
    int i, n;
    printf("Please enter a number greater thn 1.\n");
    scanf("%d", &n);
    for (i=2; i<n; i++)
        if (n%i == 0)
            break;
    if (i < n)
        printf("Your number is NOT prime.\n");
    else
        printf("You entered a prime number!\n");
    return 0;
}
```