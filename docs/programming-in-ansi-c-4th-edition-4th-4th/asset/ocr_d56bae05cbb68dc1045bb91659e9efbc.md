![](bbox=[0.07, 0.06, 0.47, 0.37])

**Example 6.5** The program in Fig. 6.8 illustrates the use of the break statement.

The program reads a list of positive values and calculates their average. The for loop written to read 1000 values. However, if we want the program to calculate the average of set of values less than 1000, then we must enter a 'negative' number after the last value in the list, to mark the end of input.

```
```c
main()
{
    int m;
    float x, sum, average;
    printf("This program computes the average of a set of numbers\n");
    printf("Enter values one after another\n");
    printf("Enter a NEGATIVE number at the end.\n\n");
    sum = 0;
    for (m = 1 ; m < 1000 ; ++m)
    {
        scanf("%f", &x);
        if (x < 0)
            break;
        sum += x ;
    }
    average = sum/(float)(m-1);
    printf("\n");
}
```
```

```
```c
printf("Number of values = %d\n", m-1);
printf("Sum = %f\n", sum);
printf("Average = %f\n", average);

Output
This program computes the average of a set of numbers
Enter a value one after another
Enter a NEGATIVE number at the end.
21 23 24 22 26 22 -1
Number of values = 6
Sum = 138.000000
Average = 23.000000
```
```

# **Fig. 6.8** Use of break in a program

Each value, when it is read, is tested to see whether it is a positive number or not. If it is positive, the value is added to the sum; otherwise, the loop terminates. On exit, the average of the values read is calculated and the results are printed out.

**Example 6.6** A program to evaluate the series
1/x = 1 + x + x^2 + x^3 + ..... + x^n

for -1 < x < 1 with 0.01 per cent accuracy. The goto statement is used to exit the loop on achieving the desired accuracy.

We have used the for statement to perform the repeated addition of the terms in the series. Since it is an infinite series, the evaluation of the function is terminated when the term x^n reaches the desired accuracy. The value of n that decides the number of loop operations is not known and therefore we have decided arbitrarily a value of 100, which may or may not result in the desired level of accuracy.

```
```c
#define LOOP 100
#define ACCURACY 0.0001
main()
{
    int n;
    float x, term, sum;
    printf("Input value of x : ");
    scanf("%f", &x);
    sum = 0 ;
    for (term = 1, n = 1 ; n < LOOP ; ++n)
    {
        sum += term ;
        if (term < ACCURACY)
```
```