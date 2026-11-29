```
```c
for(i=0;size-i;i++)
{
    for(j=1;size-j;j++)
    {
        avg = a[j]+a[i];
        meandiff=a[j]-a[i];
        eval = 2 * a[j]-abs(meandiff) -
        avg;
        if(eval)
        {
            temp = a[i];
            a[i] = a[j];
            a[j] = temp;
        }
    }
}
for(i=0;size - i; i++)
{
    printf("%d\t",a[i]);
}
}```
```

# Explanation

Here we have swapped the array using insertion sort but while checking the condition we have used it in a bit different way. That is to check i<=size we have used size-i, so that if value of i equals the size then their difference is zero and which means that the condition is false. Similarly, to check a[i] >a[j] we use three statements. That is we find the sum of both avg then we calculate the difference meandiff then calculate eval by subtracting avg and the absolute value of meandiff from 2 multiplied with a[j], then the condition value is stored in eval.