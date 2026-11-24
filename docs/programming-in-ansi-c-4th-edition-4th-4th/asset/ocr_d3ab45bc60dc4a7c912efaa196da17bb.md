```
double q;
printf("\n");
printf("2 to power n      n      2 to power -n\n");
printf("-------------------------------------\n");
p = 1;
for (n = 0; n < 21 ; ++n) /* LOOP BEGINS */
{
   if (n == 0)
      p = 1;
   else
      p = p * 2;
   q = 1.0/(double)p ;
   printf("%10d %10d %20.12f\n", p, n, q);
} /* LOOP ENDS */
printf("-------------------------------------\n");
```

| 2 to power n | n | 2 to power -n |
| :--- | :--- | :--- |
| 1 | 0 | 1.000000000000 |
| 2 | 1 | 0.500000000000 |
| 4 | 2 | 0.250000000000 |
| 8 | 3 | 0.125000000000 |
| 16 | 4 | 0.062500000000 |
| 32 | 5 | 0.031250000000 |
| 64 | 6 | 0.015625000000 |
| 128 | 7 | 0.007812500000 |
| 256 | 8 | 0.003906250000 |
| 512 | 9 | 0.001953125000 |
| 1024 | 10 | 0.000976562500 |
| 2048 | 11 | 0.000488281250 |
| 4096 | 12 | 0.000244140625 |
| 8192 | 13 | 0.000122070313 |
| 16384 | 14 | 0.000061035156 |
| 32768 | 15 | 0.000030517578 |
| 65536 | 16 | 0.000015258789 |
| 131072 | 17 | 0.000007629395 |
| 262144 | 18 | 0.000003814697 |
| 524288 | 19 | 0.000001907349 |
| 1048576 | 20 | 0.000000953674 |

# Fig. 6.4 Program to print 'Power of 2' table using for loop

Note that the initialization section has two parts p = 1 and n = 1 separated by a comma. Like the initialization section, the increment section may also have more than one part. For example, the loop

```
for (n=1, m=50; n<=m; n=n+1, m=m-1)
{
   p = m/n;
   printf("%d %d %d\n", n, m, p);
}
```

is perfectly valid. The multiple arguments in the increment section are separated by commas.

The third feature is that the test-condition may have any compound relation and the testing need not be limited only to the loop control variable. Consider the example below:

```
sum = 0;
for (i = 1; i < 20 && sum < 100; ++i)
{
   sum = sum+i;
   printf("%d %d\n", i, sum);
}
```

The loop uses a compound test condition with the counter variable i and sentinel variable sum. The loop is executed as long as both the conditions i < 20 and sum < 100 are true. The sum is evaluated inside the loop.

It is also permissible to use expressions in the assignment statements of initialization and increment sections. For example, a statement of the type for (x = (m+n)/2; x > 0; x = x/2)

is perfectly valid.

Another unique aspect of for loop is that one or more sections can be omitted, if necessary. Consider the following statements:

```
m = 5;
for ( ; i = 100 ; )
{
   printf("\n   %d\n", m);
   m = m-5;
}
```

Both the initialization and increment sections are omitted in the for statement. The initialization has been done before the for statement and the control variable is incremented inside the loop. In such cases, the sections are left blank. However, the semicolons separating the sections must remain. If the test-condition is not present, the for statement sets up an 'infinite' loop. Such loops can be broken using break or goto statements in the loop.

We can set up time delay loops using the null statement as follows:

```
for ( j = 1000; j > 0; j = j-1)
;
```