# Program 10: Find the Sum of Last Two Digits of an Integer Number using multiple functions

```
#include<stdio.h>
int addTwoDigits(int n);
int lastDigit(int n);
int secondLastDigit(int n);
int main()
{
    int sum = 0,number;
    printf("Enter an integer number: ");
    scanf("%d",&number);
    sum = addTwoDigits(number);
    printf("Sum of last two digits is = %d\n",sum);
    return 0;
}
// User defined function 1
int addTwoDigits(int n)
{
    int result = 0;
    result = lastDigit(n) + secondLastDigit(n);
    return result;
}
// User defined function 2
int lastDigit(int n)
{
    return (n%10);
}
// User defined function 3
int secondLastDigit(int n)
{
    return ((n/10)%10);
}
```