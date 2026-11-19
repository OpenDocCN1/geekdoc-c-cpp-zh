# 3.2 (Check numbers) Write a program that prompts the user to enter two integers and checks whether the first number is divisible by the second. Here is a sample run:

```
Enter two integers: 2 3
2 is not divisible by 3
```

```
Enter two integers: 22 2
22 is divisible by 2
```

# 3.3 (Algebra: solve 2 x 2 linear equations) You can use Cramer's rule to solve the following 2 x 2 system of linear equation:

ax + by = e           x = (ed - bf) / (ad - bc)
cx + dy = f           y = (af - ec) / (ad - bc)

Write a program that prompts the user to enter a, b, c, d, e, and f, and displays the result. If ad - bc is 0, report that “The equation has no solution.”

```
Enter a, b, c, d, e, f: 9.0 4.0 3.0 -5.0 -6.0 -21.0
x is -2.0 and y is 3.0
```

```
Enter a, b, c, d, e, f: 1.0 2.0 2.0 4.0 4.0 5.0
The equation has no solution
```

# 3.4 (Check the speed) Write a program that prompts the user to enter the speed of a vehicle. If speed is less than 20, display too slow; if speed is greater than 80, display too fast; otherwise, display just right.

# 3.5 (Find future dates) Write a program that prompts the user to enter an integer for today's day of the week (Sunday is 0, Monday is 1, ..., and Saturday is 6). Also, prompt the user to enter the number of days after today for a future day and display the future day of the week. Here is a sample run:

```
Enter today's day: 1
Enter the number of days elapsed since today: 3
Today is Monday and the future day is Thursday
```

```
Enter today's day: 0
Enter the number of days elapsed since today: 31
Today is Sunday and the future day is Wednesday
```

# 3.6 (Health application: BMI) Revise Listing 3.2, ComputeAndInterpretBMI.cpp, to let the user enter weight, feet, and inches. For example, if a person is 5 feet, 10 inches, you will enter 5 for feet and 10 for inches. Here is a sample run: