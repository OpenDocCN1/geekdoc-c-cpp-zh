```
```c
case 'b': // brick
    mz -> cells[indrow][indcol] = -1; // unreachable
}
indcol ++;
}
indrow ++;
indcol = 0;
fclose (fptr);
return true;
}
```
```

The shortest distance from the starting point is zero (the starting point itself). A negative number can be used to mark bricks because the strategy described above does not enter a cell if the cell's value is smaller. The readMaze function initializes every cell to -1 (line 53). Then, the exit or corridor cell is marked by a number larger than the largest possible distance (line 76). This program uses 2 x width x height plus 1 as the largest possible distance. For the starting point, the distance is marked 0 (line 79). The next function prints the maze's cells. This can ensure that the maze has been read correctly.

```
```c
void printMaze(Maze * maz)
{
    if (maz == NULL
    {
    return;
    }
    int indrow;
    int indcol;
    for (indrow = 0; indrow < (maz -> numrow); indrow ++)
    {
    for (indcol = 0; indcol < (maz -> numcol); indcol ++)
    {
    printf("%4d ", maz -> cells[indrow][indcol]); }
    printf("\n");
    }
}
```
```

Before the program ends, the memory allocated for the maze should be freed:

```
```c
void freeMaze(Maze * maz)
{
    int indrow;
    for (indrow = 0; indrow < (maz -> numrow); indrow ++)
    {
    free ((maz -> cells)[indrow]);
    }
    free (maz -> cells);
    free (maz);
}
```
```

The next function is nextDistance. Before the program enters a cell, this function is called. The function takes four arguments: a pointer to the maze, the current row, the