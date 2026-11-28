# Program 5-9 (continued)

```
// Display the total points
cout << "InThe total points are " << total << endl;
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the number of points your team has earned
so far this season. Then enter -1 when finished.

Enter the points for game 1: 2[Enter]
Enter the points for game 2: 1[Enter]
Enter the points for game 3: 3[Enter]
Enter the points for game 4: 2[Enter]
Enter the points for game 5: 1[Enter]
Enter the points for game 6: -1[Enter]

The total points are 9

# Program Output with Different Example Input Shown in Bold

Enter the number of points your team has earned
so far this season. Then enter -1 when finished.

Enter the points for game 1: -1

The total points are 0

The value -1 was chosen for the sentinel in this program because it is not possible for a team to score negative points. Notice that this program performs a priming read in line 17 to get the first value. This is done so that the while loop will not try to test the value of points until a first value has been read in. It also makes it possible for the loop to immediately terminate if the user enters -1 for the first value, as shown in the second sample run. Also note that the sentinel value is not included in the running total.

# Checkpoint

5.4 In the following program segment, which variable is the counter and which is the accumulator?

```
int number, maxNums, x = 0, t = 0;
cout << "How many numbers do you wish to enter? ";
cin >> maxNums;
while (x < maxNums)
{
    cout << "Enter the next number: ";
    cin >> number;
    t += number;
    x++;
}
cout << "The sum of those numbers is " << t << endl;
```