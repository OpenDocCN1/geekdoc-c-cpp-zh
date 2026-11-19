```
{ move(maz, row, col + 1, distance + 1); }
dest = nextDistance(maz, row, col, WEST);
if (dest > (distance + 1))
{ move(maz, row, col - 1, distance + 1); }
dest = nextDistance(maz, row, col, NORTH);
if (dest > (distance + 1))
{ move(maz, row - 1, col, distance + 1); }
dest = nextDistance(maz, row, col, SOUTH);
if (dest > (distance + 1))
{ move(maz, row + 1, col, distance + 1); }
}
```

The findDistance function finds the shortest distance of each cell from the starting cell if the cell is reachable from the starting cell. This function calls the move function explained earlier from the starting cell with distance zero. This move function will visit the reachable cells. Then, the findDistance performs post-processing by assigning -1 (i.e., unreachable) to the cells whose distances are too long.

```
void findDistance(Maze * maz)
{
if (maz == NULL) { return; }
move(maz, maz -> startrow, maz -> startcol, 0);
// mark unreachable cells as -1
int row, col;
int maxlength = 2 * (maz -> numrow) * (maz -> numcol) + 1;
for (row = 0; row < (maz -> numrow); row ++)
{
for (col = 0; col < (maz -> numcol); col ++)
{
if ((maz -> cells[row][col] == maxlength)
{ maz -> cells[row][col] = -1; }
}
}
}
```

The main function is shown below:

```
// CH24: main.c
#include <stdio.h>
#include <stdlib.h>
#include "stdbool.h"
#include "maze.h"
int main(int argc, char * * argv)
{
// argv[1]: input
// output uses printf
if (argc < 2) { return EXIT_FAILURE; }
Maze * maz;
bool rtv;
rtv = readMaze(argv[1], & maz);
if (rtv == false) { return EXIT_FAILURE; }
```