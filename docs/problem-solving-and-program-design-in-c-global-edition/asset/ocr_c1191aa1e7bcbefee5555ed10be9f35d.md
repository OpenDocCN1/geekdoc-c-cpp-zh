# FIGURE 7.29 (continued)

```
/* Draw hatch pattern in cell clicked */
/* recolor(row, column, color, HATCH_FILL); */

getch();
closegraph();
}

/* Draw the grid corresponding to the color values in gridArray
 * Pre:  A gridArray is defined
 * Post: A two-dimensional grid is drawn with the same number
 *       rows and columns as gridArray. The cell at row r,
 *       column c has the color value gridArray[r][c].
 */
void drawGrid(int gridArray[][NUM_COLS])
{
    int color;        /* color of cell */
    int r, c;         /* row and column element subscripts */

    /* Draw a grid cell for each array element */
    for (r = 0; r < NUM_ROWS; ++r) {
        for (c = 0; c < NUM_COLS; ++c) {
            /* Fill the cell */
            color = gridArray[r][c] % 16;   /* cell color */
            setfillstyle(SOLID_FILL, color);
            bar(c*CELL_SIZE, r*CELL_SIZE,   /* top-left corner */
                c*CELL_SIZE + CELL_SIZE,    /* bottom-right */
                r*CELL_SIZE + CELL_SIZE);   /* corner */

            /* Draw cell border */
            setcolor(WHITE);                /* border color */
            rectangle(c*CELL_SIZE, r*CELL_SIZE,   /* top-left corner */
                c*CELL_SIZE + CELL_SIZE,    /* bottom-right */
                r*CELL_SIZE + CELL_SIZE);   /* corner */
        }
    }
}

/* Report the results of a mouse click by the user.
 * Pre:  The grid is displayed
```