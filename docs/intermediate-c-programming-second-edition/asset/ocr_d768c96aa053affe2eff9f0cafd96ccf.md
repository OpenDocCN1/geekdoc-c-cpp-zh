This shows an example of the output of the printSudoku function:

```
ABCDEFGHI
1: 859472613
2: 624153879
3: 173986245
4: 987321456
5: 362845197
6: 415697382
7: 548239761
8: 736518924
9: 291764538
```

The printAllow function is used for debugging. This function prints the options for each cell. If a cell's value is already determined by the input, it is unnecessary to print the options for this cell. This function first decides whether a cell has any option (lines 142–147). If this cell has at least one option (checked at line 148), this function prints the list of allowed values.

```
void printAllow(Sudoku * sud)
{
    for (int row = 0; row < 9; row ++)
    {
        for (int col = 0; col < 9; col ++)
        {
            bool skip = true;
            int allow = 1;
            while ((allow <= 9) && (skip == true))
            {
                if (sud -> allowed[row][col][allow] == true)
                {   skip = false;   }
                allow ++;
            }
            if (skip == false)
            {
                printf("Allow at [%d][%c]: ", row + 1, col + 'A');
                for (allow = 1; allow <= 9; allow ++)
                {
                    if (sud -> allowed[row][col][allow] == true)
                    {   printf("%d ", allow);   }
                }
                printf("\n");
            }
        }
    }
}
```

The following shows examples of the output of printAllow:

```
Allow at [5][F]: 1 2 6
Allow at [5][G]: 1 4 6 8
```