```
// Values are read in by row
cout << "Enter the data one row per line" << endl;
for (int rows = 0; rows < structure.rowsFilled; rows++)
    for (int cols = 0; cols < structure.colsFilled; cols++)
        cin >> structure.table[rows][cols];
PrintArray(structure);
PrintRowsSums(structure);
PrintColumnSums(structure);
return 0;
}
```

Output:

```
Enter the number of rows and the number of columns
4 5
Enter the data one row per line
1 2 3 4 5
5 4 3 2 1
6 7 8 9 0
0 9 8 7 6
    1   2   3   4   5
1   5   4   3   2   1
5   7   3   8   2   1
6   4   7   9   0   0
Sums  9   8   7   6
Row 0: 15
Row 1: 15
Row 2: 30
Row 3: 30
Column Sums
Column 0: 12
Column 1: 22
Column 2: 22
Column 3: 22
Column 4: 12
```

+   - 11.6.1 Write a nested for loop that outputs the contents of the `allTemps` array declared in Exercise 11.4.2, with the 24 temperatures for a day on a line and 366 lines of days. (pp. 559–560)
+   - 11.6.2 What is the process called when a two-dimensional array is accessed by index? (p. 554)
+   - 11.6.3 What are the four patterns of accessing a two-dimensional array? (p. 554)
+   - 11.6.4 Write a nested for loop that outputs the average hourly temperature across 366 days of the `allTemps` array declared in Exercise 11.4.2, with the average hourly temperature on a line and 24 lines of hours. (pp. 559–560)
+   - 11.6.5 Write a declaration for a two-dimensional array for a tic-tac-toe board where we represent an empty square as O, a square with an X as 1, and a square with a O as 2, that is initialized without assignment statements with the following board state: (pp. 560–561)
+     | X | O | O |
+     |---|---|---|
+     | EMPTY | X | EMPTY |
+     | X | EMPTY | O |