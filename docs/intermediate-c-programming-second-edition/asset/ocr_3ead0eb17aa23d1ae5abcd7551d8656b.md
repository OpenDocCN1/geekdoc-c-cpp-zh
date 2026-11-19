The createSudoku function takes the one-dimensional array and fills a Sudoku structure. This function calls initSudoku to initialize the Sudoku’s attributes. Line 90 assigns a value to a cell. Please be aware that ch may be ‘0’, meaning that the value is unknown. If the value is between ‘1’ and ‘9’, this cell’s value is finalized. Line 94 sets all elements of the allowed array to false because this cell’s value is already fixed. The removeUsed function uses the numbers in the known cell to eliminate the options of unfilled cells in the same row, the same column, and the same block. The printAllow function shows the allowed options of each unfilled cell. For debugging purposes, lines 101 and 102 print the current status and the values allowed in each unfilled cell.

```
81 static void createSudoku(char * numbers, Sudoku *sud)
82 {
83     initSudoku(sud);
84     int cnt = 0;
85     for (int row = 0; row < 9; row ++)
86     {
87         for (int col = 0; col < 9; col ++)
88         {
89             char ch = numbers[cnt];
90             sud-> cells[row][col] = ch;
91             if ((ch >>= '1') && (ch <= '9'))
92             {
93                 for (int allow = 1; allow < 9; allow ++)
94                 { sud -> allowed[row][col][allow] = false; }
95                 removeUsed(sud, row, col, ch);
96                 (sud -> filled) ++;
97             }
98             cnt ++;
99         }
100     }
101 // printSudoku(sud);
102 // printAllow(sud);
103 }
```

Let’s examine the initSudoku function next. It assigns 0 to the filled attribute since no cell has been filled yet. For each cell, the allowed attribute is an array to indicate which number is allowed. The first element (index 0) is not used. The other 9 elements indicate whether the numbers are allowed. In the initial stage, all 9 numbers are allowed. Hence, line 113 assigns true to the attribute.

```
104 static void initSudoku(Sudoku * sud)
105 {
106     sud -> filled = 0;
107     for (int row = 0; row < 9; row ++)
108     {
109         for (int col = 0; col < 9; col ++)
110         {
111             sud -> allowed[row][col][0] = false;
112             for (int allow = 1; allow < 9; allow ++) // start from 1
113             { sud -> allowed[row][col][allow] = true; }
```