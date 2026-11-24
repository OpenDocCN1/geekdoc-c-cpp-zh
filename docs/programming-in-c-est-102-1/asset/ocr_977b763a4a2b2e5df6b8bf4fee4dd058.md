```
originalnum = num;
// store the number of digits of num in n
for (originalnum = num; originalnum != 0; n++)
{
    originalnum /= 10;
}
for (originalnum = num; originalnum != 0; originalnum /= 10)
{
    remainder = originalnum % 10;
    // store the sum of the power of individual digits in result
    result += pow(remainder, n);
}
printf("%d\n",n);
// if num is equal to result, the number is an Armstrong number
if (result == num)
    printf("%d is an Armstrong number.", num);
else
    printf("%d is not an Armstrong number.", num);
return 0;
}
```

```
OUTPUT
Enter an integer: 153
153 is an Armstrong number.
Enter an integer: 431
431 is not an Armstrong number.
```

| Experiment 7: | Read n integers, store them in an array and find their sum and average. |
|---|---|

```
/*Read n integers, store them in an array and find their sum and average*/
#include <stdio.h>
int main()
{
    int a[20],i,n,sum,avg;
```