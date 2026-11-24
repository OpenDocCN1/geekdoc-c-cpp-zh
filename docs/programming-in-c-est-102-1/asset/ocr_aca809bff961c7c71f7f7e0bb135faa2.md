```
for(i=2;i <= n-1; i++)
{
if(n%i == 0)
{
flag = 1;
}
}
if (flag == 1)
printf("%d is not a prime number.",n);
else
printf("%d is a prime number.",n);
}
```

The parentheses in checkPrimeNumber(int n) is not empty; thus statement inside the main() function indicates that argument is passed into the function.

The return type of the function is void. Hence, no value is returned from the function.

# 4.1.7.4 Function with arguments and with return value

# Example 5: Checking a given number is prime or not.

```
#include <stdio.h>
int checkPrimeNumber(int n);
int main()
{
int n,num;
printf("Enter a positive integer: ");
scanf("%d",&n);
num = checkPrimeNumber(n);
if (num == 1)
printf("%d is not a prime number.",n);
else
printf("%d is a prime number.",n);
return 0;
}
//returns value and arguments are passed
int checkPrimeNumber(int n)
```