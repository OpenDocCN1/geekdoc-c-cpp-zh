# Program 5-12 (continued)

```
// Read in the points for game 1
cout << "Enter the number of points your team has earned\n";
cout << "so far this season. Then enter -1 when finished.\n\n";
cout << "Enter the points for game " << game << ": ";
cin >> points;
// Loop as long as the end sentinel has not yet been entered
while (points != -1)
{ // Add point just read in to the accumulator
   total += points;
   // Enter the points for the next game
   game++;
   cout << "Enter the points for game " << game << ": ";
   cin >> points;
}
// Display the total points
cout << "\nThe total points are " << total << endl;
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the number of points your team has earned
so far this season. Then enter -1 when finished.

Enter the points for game 1: **2[Enter]**
Enter the points for game 2: **1[Enter]**
Enter the points for game 3: **3[Enter]**
Enter the points for game 4: **2[Enter]**
Enter the points for game 5: **1[Enter]**
Enter the points for game 6: **-1[Enter]**

The total points are 9

# Program Output with Different Example Input Shown in Bold

Enter the number of points your team has earned
so far this season. Then enter -1 when finished.

Enter the points for game 1: -1

The total points are 0

The value -1 was chosen for the sentinel in this program because it is not possible for a team to score negative points. Notice that this program performs a priming read in line 17 to get the first value. This is done so the while loop will not try to test the value of points until a first value has been read in. It also makes it possible for the loop to immediately terminate if the user enters -1 for the first value, as shown in the second sample run. Also note that the sentinel value is not included in the running total.