# Program 5-7 (continued)

```
while ((lastNum < 2) || (lastNum > 10))
{
    cout << "Please enter an integer between 2 and 10: ";
    cin >> lastNum;
}
// Display the table
cout << "\nNumber Square\n";
cout << "-------------\n";
num = 1; // Set the counter to the starting value
while (num <= lastNum)
{
    cout << setw(4) << num << setw(7) << (num * num) << endl;
    num++; // Increment the counter
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

This program will display a table of integer
numbers and their squares, starting with 1.
What should the last number be?
Enter an integer between 2 and 10: 3[Enter]
Number Square
-------------
1 1
2 4
3 9

# 5.5 Keeping a Running Total

CONCEPT: A running total is a sum of numbers that accumulates with each iteration of
a loop. The variable used to keep the running total is called an accumulator.

Many programming tasks require you to add up a series of numbers. For example, if
you want to find the average of a set of numbers, you must first add them up. Programs
that add a series of numbers typically use two elements:

+   - A loop that reads each number in the series.
+   - A variable that accumulates the total of the numbers as they are read.

The variable that is used to accumulate the total of the numbers is called an accumulator.
It is often said that the loop keeps a running total because it accumulates the total as it
reads each number in the series. Figure 5-4 shows the general logic of a loop that
calculates a running total.