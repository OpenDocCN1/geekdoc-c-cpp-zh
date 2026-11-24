# Example: The Difference Style Can Make

For a single illustration of the difference style can make, take a look at the two programs below:

```
Program #1
============
#include <stdio.h>
int main() {
    printf("Enter a number.\n"); int a,b; scanf("%d", &a);
    for (b=1;b<=a;b++)
    if (b*(a/b) == a) printf("%d%d%d\n",b,a/b,a);
    return 0;
}
```

```
Program #2
============
// Arup Guha
// 11/16/09
// A short program that asks the user for a positive integer and
// writes that integer in all possible ways as a product of two
// integers, with order mattering.
#include <stdio.h>

int main() {
    int number, factor;

    // Get the number from the user.
    printf("Enter a number.\n");
    scanf("%d", &number);

    // Loop through all possible first factors.
    for (factor=1; factor<=number; factor++) {

        // Use integer division to check if this product works.
        if (factor*(number/factor) == number)
            printf("%d%d%d\n", factor, number/factor, number);
    } // end for

    return 0;
}
```

These two programs are identical in content, but clearly, the second is much, much easier to read and edit. Not surprisingly, in creating this example, I had five syntax errors in typing in the first example and zero when typing in the second example.