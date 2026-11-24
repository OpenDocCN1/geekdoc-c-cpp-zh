![](bbox=[0.15, 0.06, 0.28, 0.23])

During the first trip, three pairs of items are compared and interchanged whenever needed. It should be noted that the number 80, the largest among the items, has been moved to the bottom at the end of the first trip. This means that the element 80 (the last item in the new list) is not considered any further. Therefore, trip-2 requires only two pairs to be compared. This time, the number 65 (the second largest value) has been moved down the list. Notice that trip-3 brings the smallest value 10 up by one level. The number of steps will be over when a trip in a trip is reduced by one for each trip made. The entire process will be over when a trip contains only one step. If the list contains n elements, then the number of comparisons involved would be n(n-1)/2.

```
Program
#define N 10
main( )
{
    int i,j,n;
    float median,a[N],t;
    printf("Enter the number of items\n");
    scanf("%d", &n);
    /* Read values into array a */
    for(i = 0; i < = n-1; i++)
    scanf("%f", &a[i]);
    /* Sorting begins */
    for (i = 1; i < = n-1 ; i++)
    {
        /* Trip-1 begins */
        for (j = 1; j < = n-i ; j++)
        {
            if (a[j-1] < a[j+1])
            /* Interchanging values */
            {
                t = a[j];
                a[j] = a[j+1];
                a[j+1] = t;
            }
            else
                continue ;
```

```
} /* sorting ends */
/* calculation of median */
if ( n % 2 == 0 )
    median = (a[n/2] + a[n/2+1])/2.0 ;
else
    median = a[n/2 + 1];
/* Printing */
for ( i = 1 ; i < = n ; i++)
    printf("%f", a[i]);
printf("\nMedian is %fn", median);
```

Output
Enter the number of items
5
Input 5 values
1.11 2.22 3.333 4.444 5.555
5.555000 4.444000 3.333000 2.222000 1.11000
Median is 3.333000
Enter the number of items
6
Input 6 values
3 5 8 9 4 6
9.00000 8.00000 6.00000 5.00000 4.00000 3.00000
Median is 5.500000

Fig. 7.7 Program to sort a list of numbers and to determine median

# 2. Calculation of Standard Deviation

In statistics, standard deviation is used to measure deviation of data from its mean. The formula for calculating standard deviation of n items is

s = \sqrt{variance}

where

variance = \frac{1}{n} \sum_{i=1}^{n} (x_i - m)^2

and

m = mean = \frac{1}{n} \sum_{i=1}^{n} x_i