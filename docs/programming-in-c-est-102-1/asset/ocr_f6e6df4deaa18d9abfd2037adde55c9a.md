```
return sum;
}
else
{
return n;
}
```

# OUTPUT

```
Enter a positive integer: 10
Sum of 10 natural numbers is = 55
```

# Program3: Check whether a given Integer can be expressed as a Sum of Two Prime Numbers

```
#include <stdio.h>
int primechecker(int n);
int main()
{
int input,i,check=0;
printf("Enter a positive integers: ");
scanf("%d",&input);
printf("\n");
for (i = 2; i<=input/2; i++)
{
if (primechecker(i)==0)
{
if (primechecker(input-i)==0)
{
check = 1;
printf("%d Can be expressed as a sum of %d and %d \n",input,i,input-i);
}
}
}
if (check == 0)
{
printf("%d cannot be expressed as the sum of two prime numbers.\n",input);
}
```