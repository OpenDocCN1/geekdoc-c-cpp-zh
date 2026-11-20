# Program

```
/* Calculation of aggregate & percentage marks */
# include <stdio.h>
int main( )
{
    int m1, m2, m3, m4, m5, aggr ;
    float per ;
    printf ( "\nEnter marks in 5 subjects: " ) ;
    scanf ( "%d %d %d %d", &m1, &m2, &m3, &m4, &m5 ) ;
    aggr = m1 + m2 + m3 + m4 + m5 ;
    per = aggr / 5 ;
    printf ( "Aggregate Marks = %d\n", aggr ) ;
    printf ( "Percentage Marks = %f\n", per ) ;
    return 0 ;
}
```

# Output

Enter marks in 5 subjects: 85 75 60 72 56
Aggregate Marks = 348
Percentage Marks = 69.000000

![](bbox=[0.102, 0.598, 0.371, 0.632])

# [A] Which of the following are invalid C constants and why?

+   '3.15'      35,550      3.25e2
+   2e-3        'eLearning'   "show"
+   'Quest'     2^3           4 6 5 2

# [B] Which of the following are invalid variable names and why?

+   B'day       int         $hello
+   #HASH       dot.        number
+   total%Area  _main()     temp_in_Deg
+   total%      1st         stack_queue
+   variable name %name%    salary

# [C] State whether the following statements are True or False:

+   (a) C language was developed by Dennis Ritchie.