```
long unsigned n, reverse;
printf("Enter the number to be reversed\n");
scanf("%lu", &n);
reverse=0;
while (n>0)
{
    reverse=reverse*10+(n%10);
    n=n/10;
}
printf("Reversed number=%lu", reverse);
}
```

Result of the program
enter the number to be reversed
345
Reversed number=543

How does the program work? Let us discuss for n = 345.
Before entering the while loop, n = 345
reverse = 0
since 345 > 0, the condition is true and the loop is entered.

# Iteration 1

reverse = 0 * 10 + (345 % 10)
    = 0 + 5 = 5
n = 345 / 10 = 34

# Iteration 2

reverse = 5 * 10 + (34 % 10) because n = 34 now
    = 50 + 4 = 54
n = 34 / 10 = 3

# Iteration 3

reverse = 54 * 10 + (3 % 10)
    = 540 + 3 = 543
n = 3 / 10 = 0

Now, since n is not greater than 0, the program will come out of the loop and print
Reversed number = 543

# Exercise 3: Check whether the program will work for a negative number.

The points to be noted with regard to the while loop are:

The statements in the loop will continue to execute till the condition becomes false. The condition can be relational or logical. Make sure that your program will come out of the loop at