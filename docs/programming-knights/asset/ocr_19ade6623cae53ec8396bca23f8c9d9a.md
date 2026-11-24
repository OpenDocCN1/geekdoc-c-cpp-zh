```
time = hours%24;

printf("In military time, it is %d hours.\n", time);

return 0;
}
```

Military time is based on the concept of number of hours past midnight. The mod operator simply allows us to get the correct answer even if many days have elapsed, since it only cares about the leftover hours after dividing by 24.

```
(3)
#include <stdio.h>

int main() {
    int number, odd;

    printf("Enter a non-negative integer.\n");
    scanf("%d", &number);

    odd = number%2;

    printf("odd is %d\n", odd);
    printf("If this is 0, the original number was even.\n");
    printf("Otherwise the original number was odd.\n");

    return 0;
}
```

Even numbers leave a remainder of 0 when divided by 2. Odd numbers leave a remainder of 1.

```
(4)
#include <stdio.h>

int main() {
    int number, digit;

    printf("Enter a non-negative integer.\n");
    scanf("%d", &number);

    digit = number%10;

    printf("The last digit of your number is %d.\n", digit);

    return 0;
}
```