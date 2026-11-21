The simulation's basic parameters are the size of the 2D grid, the initial number of particles, the number of iterations, and the initial crystal "seed", i.e., the fixed part to which particles will start attaching as the simulation progresses. In the code provided below, the seed is a cell fixed in the center of the 2D grid, while the remaining parameters can be provided as command-line parameters. The following structure definition is used for holding the positions of moving particles:

```
typedef struct PartStr
{
    int x;
    int y;
} PartStr;
```

If the particles are maintained in an array of type PartStr, then a single simulation step can be done with the following function:

```
// File : dla_core.c
/* Parameters:
 * pic: (in) pointer to a 2D array of type int
 * rows: (in) number of rows in array pic
 * cols: (in) number of columns in array pic
 * p: (in/out) array holding particles
 * particles: (in/out) pointer to particle counter
 * changes: (out) pointer to array holding pending changes
 * to pic array
 * numChanges: (out) pointer to the counter of pending changes
 */
void dla_evolveList( int *pic, int rows, int cols, PartStr *p, int *particles, PartStr *changes, int *numChanges)
{
    int i;
    *numChanges=0;

    for ( i = 0; i < *particles; i++)
    {
        int new_x = p[i].x + three_way ();
        if (new_x == 0) // bounce off boundaries
            new_x = 1;
        else if (new_x == cols - 1)
            new_x = cols - 2;

        int new_y = p[i].y + three_way ();
        if (new_y == 0) // bounce off boundaries
            new_y = 1;
        else if (new_y == rows - 1)
            new_y = rows - 2;

        if (pic[new_y * cols + new_x] == 0) // steps into empty <-
        space
        {
            int turnCrystal = check_proxim (pic, cols, new_x, new_y);
            if (turnCrystal <0)
```