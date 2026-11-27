and rerun the program using the same sample data, we get the following results:

```
Enter the sales for day 1: 201.57[Enter]
Enter the sales for day 2: 209.60[Enter]
Enter the sales for day 3: 207.90[Enter]
```

| Sales Figures |
|---|
| Day 1: 201.57 |
| Day 2: 209.60 |
| Day 3: 207.90 |
| Total: 619.07 |

By using fixed and setprecision together, we get the desired output. Notice in this case, however, we set the precision to 2, the number of decimal places we wish to see, not to 8.

# The showpoint Manipulator

Another useful manipulator is showpoint, which indicates that a decimal point should be printed for a floating-point number, even if the value being displayed has no decimal digits. Program 3-19 illustrates the use of fixed, setprecision, and setprecision. As with setprecision, the fixed and showpoint manipulators remain in effect until the programmer explicitly changes them.

Program 3-19