current column, and the intended direction. If the intended direction is north, the row decrements by one. If the intended direction is east, the column increments by one. Lines 133–136 check whether the row and the column are valid. If either is invalid, this function returns –1 to indicate this move is invalid. The bricks are already marked –1 earlier. If the cell is valid, the function returns the value stored at the cell. If this is not a brick, it is a current distance from the starting point. If a cell has not been visited, the value is 2 x width x height plus 1.

```
122 static int nextDistance(Maze * maz, int row, int col, int dir)
123 {
124 /* (row, col) is the current location */
125 switch (dir)
126 {
127 case NORTH: row --; break;
128 case SOUTH: row ++; break;
129 case WEST: col --; break;
130 case EAST: col ++; break;
131 }
132 // check invalid index, -1 means cannot enter the cell
133 if (row < 0) { return -1; }
134 if (row >= (maz -> numrow)) { return -1; }
135 if (col < 0) { return -1; }
136 if (col >= (maz -> numcol)) { return -1; }
137 // valid index, check the cell
138 return (maz->cells)[row][col];
139 }
```

Next, let's consider the move function. This function finds the shortest distance of each reachable cell. This is a recursive function and it takes advantage of the stack memory for function calls. When this function enters a cell, it marks the distance (line 148). Then, the function checks whether it is possible to move to neighbor cells. This function calls nextDistance to obtain the current distance of a neighbor cell and store the result in dest. If dest is greater than this cell's distance plus one, entering the neighbor cell can shorten the distance and this function enters the neighbor cell by calling itself. Please notice how row, col, and distance change in the call. If it is impossible to enter any neighbor cell and shorten the neighbor's distance, this cell has reached a dead end. The function does not call itself and the function goes back (by popping the top frames).

```
140 static void move(Maze * maz, int row, int col, int distance)
141 {
142 int dest; // the distance from this cell to the starting point
143 if (distance == -1)
144 {
145 fprtint(stderr, "WRONG. Enter a brick.\n");
146 return;
147 }
148 (maz -> cells)[row][col] = distance;
149 // move if the a neighbor's distance is larger
150 // than the current distance + 1
151 dest = nextDistance(maz, row, col, EAST);
152 if (dest > (distance + 1)) // move can shorten the distance
```