(1, B) may choose 1. Figure 25.5 (b) shows the state after both (1, A) and (1, B) have been filled; the gray background indicates that both are guesses. Cell (1, C) is already filled by 6. The next unfilled cell is (1, D) and the options are 2, 4, 5, and 8. It is temporarily set to 2. This process continues for (1, E) and (1, F), as shown in Figure 25.5 (c). At this point, cell (1, G) has no solution. Row 1 has already used 1, 2, 4, 5, 6, 8, and 9. Column G already has 3, 7, and 8. To find a solution for (1, G), we go back (i.e., backtrack) and check the most recently filled cell (1, F). Cell (1, F) has no other solution, either. We go further back to (1, E) and it has no other solution unless (1, B) is changed. Our earlier guess for (1, B) is incorrect. It is necessary to go back (again, backtrack) and modify the guess for (1, B). The next option for (1, B) is 7. After selecting 7 for (1, B), (1, D) can select 2 again; (1, E) can select 4; (1, F) can select 5. Again, (1, G) has no solution. This means one (or possibly more than one) earlier guess is wrong. It is necessary to backtrack and change the guess. Suppose (1, F) chooses 8. Now, (1, G) can choose 4 and (1, H) can choose 3. This process continues until finding a solution (when all cells are filled and the numbers meet the three rules) or concluding that there is no solution. This guess-backtrack is very similar to the solution for the maze. For the maze, at an intersection, we guess a direction and move forward to that cell. We go as far as possible. If a dead end is encountered, we move back to the intersection and choose a different option. For Sudoku, we guess the number of a cell and move forward to fill as many cells as possible. If we encounter the situation when a cell has no solution, we move backward and change our earlier guesses.

# 25.3 Implement the Solution

This is a sample input file. If a cell is unfilled, it is marked as 0.

```
1 082400370
2 043267089
3 090385000
4 005003060
5 301020507
6 020500800
7 000654030
8 430892750
9 058001690
```

The implementation uses a structure called Sudoku. It has three attributes: (1) filled stores the number of cells that have the final values; (2) cells stores the values of the cells; and (3) allow stores the list of allowed values for each cell. If value n is allowed at cell[r][c], then allowed[r][c][n] is true; otherwise, it is false. Initially, each cell allows all possible values from 1, 2, ..., 9.

```
1 // sudoku.h
2
3 #ifndef SUDOKU_H
4 #define SUDOKU_H
5
6 #include <stdbool.h>
7
8 typedef struct
9 {
10 int filled; // how many cells' values are final
```