Click here to view code image

```
Enter the year to be tested:
1955
Nope, it's not a leap year.
```

# Program 6.5 Output (Rerun)

Click here to view code image

```
Enter the year to be tested:
2000
It's a leap year.
```

# Program 6.5 Output (Rerun)

Click here to view code image

```
Enter the year to be tested:
1800
Nope, it's not a leap year.
```

The previous examples use a year that is not a leap year because it isn't evenly divisible by 4 (1955), a year that is a leap year because it is evenly divisible by 400 (2000), and a year that isn't a leap year because it is evenly divisible by 100 but not by 400 (1800). To complete the run of test cases, you should also try a year that is evenly divisible by 4 and not by 100. This is left as an exercise for you.

We mentioned that Objective-C gives the programmer a tremendous amount of flexibility in forming expressions. For instance, in the previous program, you did not have to calculate the intermediate results rem_4, rem_100, and rem_400; you could have performed the calculation directly inside the if statement, as follows:

Click here to view code image

```
if ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )
```

Using blank spaces to set off the various operators still makes the previous expression readable. If you decided to ignore this and removed the unnecessary set of parentheses, you could end up with an expression that looked like this:

Click here to view code image

```
if(year%4==0&&year%100!=0||year%400==0)
```

This expression is perfectly valid and, believe it or not, executes identically to the expression shown immediately before it. Obviously, those extra blanks go a long way toward aiding our understanding of complex expressions.