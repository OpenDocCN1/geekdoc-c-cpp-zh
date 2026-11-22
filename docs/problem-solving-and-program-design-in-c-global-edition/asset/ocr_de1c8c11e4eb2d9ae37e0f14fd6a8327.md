# FIGURE 7.29 Program to Draw a Two-Dimensional Grid

```
/* Draws a grid and displays the row, column
 * of a selected cell
 */
#include <graphics.h>
#include <stdio.h>

#define NUM_ROWS 5
#define NUM_COLS 6
#define CELL_SIZE 50 /* dimensions of a square cell */

void drawGrid(int gridArray[][NUM_COLS]);
void reportResult(int *row, int *column, int *color);
void recolor(int r, int c, int color, int pattern);

int main(void)
{
  int gridArray[NUM_ROWS][NUM_COLS] =
    { {0, 0, 0, 0, 0, 0},
      {2, 4, 2, 4, 2, 4},
      {1, 2, 3, 4, 5, 6},
      {2, 3, 4, 15, 6, 7},
      {5, 5, 5, 5, 5, 5}
    };

  int width = CELL_SIZE * NUM_COLS;
  int height = CELL_SIZE * NUM_ROWS + 100;
  int row, column; /* row, column of cell clicked */
  int color; /* color of cell clicked */
  char message[100] = "Select a cell by clicking it";

  initwindow(width, height, "Grid");
  outtextxy(100, height - 50, message);

  drawGrid(gridArray); /* Draw and color the grid */

  /* Get position and color of cell clicked */
  reportResult(&row, &column, &color);
  printf("You clicked the cell in row %d, column %d\n",
    (row + 1), (column + 1));

```