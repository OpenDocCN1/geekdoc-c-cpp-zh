# Experiment 4: Read 3 integer values and find the largest among them.

```
//problem 4:--Read 3 integer values and find the largest amoung them
#include <stdio.h>
int main() {
 int a, b, c;
 printf("Enter three numbers: \n");
 scanf("%d %d %d", &a, &b, &c);
 if (a >= b && a >= c)
 printf("%d is the largest number.\n", a);
 else if (b >= c)
 printf("%d is the largest number.\n", b);
 else
 printf("%d is the largest number.\n", c);
 return 0;
}
```

OUTPUT

```
Enter three numbers:
20 30 40
40 is the largest number.
```

# Experiment 5: Read a Natural Number and check whether the number is prime or not.

```
// Read a Natural Number and check whether the number is prime or not
#include <stdio.h>
int main() {
 int n, i, flag = 0;
 printf("Enter a positive integer: ");
 scanf("%d", &n);
 for (i = 2; i <= n / 2; ++i) {
 // condition for non-prime
 if (n % i == 0)
 {
```