```
3 const int NUMBER_OF_QUEENS = 8; // Constant: eight queens
4 int queens[NUMBER_OF_QUEENS];
5
6 // Check whether a queen can be placed at row i and column j
7 bool isValid(int row, int col)
8 {
9 for (int i = 1; i <= row; i++)
10 if (queens[row - i] == column // Check column
11 || queens[row - i] == column - i // Check upper left diagonal
12 || queens[row - i] == column + i) // Check upper right diagonal
13 return false; // There is a conflict
14
15 return true; // No conflict
16 }
17
18 // Display the chessboard with eight queens
19 void printResult()
20 {
21 cout << "\n\n";
22 for (int row = 0; row < NUMBER_OF_QUEENS; row++)
23 {
24 for (int column = 0; column < NUMBER_OF_QUEENS; column++)
25 if (column == queens[row] ? "| Q : " : "| ");
26 cout << "\n";
27 }
28 }
29
30 // Search to place a queen at the specified row
31 bool search(int row)
32 {
33 if (row == NUMBER_OF_QUEENS) // Stopping condition
34 return true; // A solution found to place 8 queens in 8 rows
35
36 for (int column = 0; column < NUMBER_OF_QUEENS; column++)
37 {
38 queens[row] = column; // Place a queen at (row, column)
39 if (isValid(row, column) && search(row + 1))
40 return true; // Found, thus return true to exit for loop
41 }
42
43 // No solution for a queen placed at any column of this row
44 return false; // not found
45 }
46
47 int main()
48 {
49 search(0); // Start search from row 0. Note row indices are 0 to 7
50 printResult(); // Display result
51
52 return 0;
53 }
```

| | Q | | | | | | |
|---|---|---|---|---|---|---|---|
| | | | | Q | | | |
| | | | | | | | Q |

![](bbox=[0.745, 0.815, 0.795, 0.865])