```
int i, j, n, x;
for (n=0; n < N; ++n)
{
    printf("Enter employees in Group - %d : ",n+1);
    scanf("%d", &x);
    value[n] = x;
    printf("%d\n",value[n]);
}
printf("\n");
printf("(%n");
for (n = 0 ; n < N ; ++n)
{
    for (i = 1 ; i <= 3 ; ++i)
    {
        if ( i == 2)
            printf("Group-%d |",n+1);
        else
            printf("|");
        for ( j = 1 ; j <= value[n] ; ++j)
            printf("*");
        if ( i == 2)
            printf("(%d\n", value[n]);
        else
            printf("\n");
    }
    printf("\n");
}
```

# Output

Enter employees in Group - 1 : 12
12
Enter employees in Group - 2 : 23
23
Enter employees in Group - 3 : 35
35
Enter employees in Group - 4 : 20
20
Enter Employees in Group - 5 : 11
11

```
Group-1 |***********| (12)
***************
```

```
Group-2 ***************** (23)
Group-3 ******************* (35)
Group-4 ************ (20)
Group-5 ********* (11)
```

# Fig. 6.13 Program to draw a histogram

# 3. Minimum Cost

Problem: The cost of operation of a unit consists of two components C1 and C2 which can be expressed as functions of a parameter p as follows:
C1 = 30 - 8p
C2 = 10 + p^2

The parameter p ranges from 0 to 10. Determine the value of p with an accuracy of + 0.1 where the cost of operation would be minimum.

# Problem Analysis:

Total cost = C1 + C2 = 40 - 8p + p^2
The cost is 40 when p = 0, and 33 when p = 1 and 60 when p = 10. The cost, therefore, decreases first and then increases. The program in Fig. 6.14 evaluates the cost at successive intervals of p (in steps of 0.1) and stops when the cost begins to increase. The program employs break and continue statements to exit the loop.

# Program

```
main()
{
    float p, cost, pl, costl;
    for (p = 0; p <= 10; p = p + 0.1)
    {
        cost = 40 - 8 * p + p * p;
        if (p == 0)
        {
            costl = cost;
```