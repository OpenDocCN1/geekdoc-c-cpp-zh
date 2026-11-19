```
maze[i][j] = ' '; // initialize with space
}
}
}
```

```
// Add 'X' into the maze at random positions
void randommaze(int r, int c) {
 int i, j, d;
 for (i = 1; i < r - 1; i++) {
 for (j = 1; j < c - 2; j++) {
 d = rand();
 if (triple(d)) {
 maze[i][j] = 'X';
 }
 }
 }
 i = rand() % (r - 2) + 1;
 j = rand() % (c - 3) + 1;
 maze[i][j] = 'S'; // define Starting point
 do {
 i = rand() % (r - 2) + 1;
 j = rand() % (c - 3) + 1;
 } while (maze[i][j] == 'S');
 maze[i][j] = 'G'; // define Goal point
}
```

```
// Print the maze
void printmaze(int r, int c) {
 int i, j;
 for (i = 0; i < r; i++) {
 for (j = 0; j < c; j++)
 printf("%c", maze[i][j]);
 printf("\n");
 }
}
```

```
void main() {
 int row, column;
 printf("Please enter two integers, which must be greater than 3 and
 less than maxrow and maxcolumn, respectively\n");
 scanf("%d%d", &row, &column);
 while (((row <= 3) || (column <= 3) || (row >= maxrow) || (column >=
 maxcolumn)) {
 printf("Both integers must be greater than 3. Row must be less
 than %d, and column less than %d. Please reenter\n", maxrow, maxcolumn);
```