
![](img/b600ed831cda07dfedb629b85747f559_416_0.png)

Figure 12.9 Recursion tree of the procedure that solves the subset sum problem for S = {2, 6, 3, 5} and x = 8.

Therefore, the condition in line 10 makes sure that the new sum is less than or equal to x before including the element, and proceeding to make additional recursive calls. If the condition is True the method expands the partial solution with the corresponding candidate (line 13), updates psum (line 16), and carries out the recursive call (line 19). Afterwards, it is not necessary to restore the value of psum (in line 22) since in the first iteration of the loop k=0, which implies that the value of psum is not modified. Lastly, the algorithm sets the value of the partial solution to zero at position i when terminating, which is necessary in order to print the partial solutions correctly in the base case (its n-i last items must always be zero).

Finally, Figure 12.9 shows the recursion tree of the method print_subset_sum, for S = {2, 6, 3, 5} and x = 8. The partial solutions are constructed at each level as in the methods in Section 12.2.1. When descending through a left branch the algorithm does not include the i-th element of S in T, but it incorporates it when advancing down a right branch. In this case the numbers next to the nodes indicate the sum of the items included in the partial solutions (i.e., psum) when invoking the method. Observe that the tree is pruned as soon as it finds a solution that satisfies (12.1), or if it detects that the sum of the elements in T is greater than x. Lastly, a call to print_subset_sum_wrapper([2, 6, 3, 5], 8) produces the correct result:

```
{3, 5}
{2, 6}
```

Finally, observe that without the assignment in line 25, the partial solution would hold a 1 in its third position when reaching the base case associated with the subset {2, 6, 3}, and the method would print {2, 6, 3}.

## 12.5 PATH THROUGH A MAZE

This section describes a backtracking algorithm for finding a path through a maze, such as the one illustrated in Figure 12.10(a). A maze is defined as a rectangular array of cells that can either be empty or constitute a wall. We will code it by using a list of lists (of characters), denoted as M, where the first list will contain the cells of the top row of the maze (from left to right), the second list will represent the row below the first one, and so on. In order to define a maze a user can write each row as a line of characters, separated by a space bar character, as shown in (b). Specifically, an 'E' indicates an empty cell, which can be traversed by a path, and a 'W' indicates a wall. Since it is time consuming to enter large mazes manually, it is convenient to store the array of characters in a file that can be loaded automatically when running the program (this is also beneficial for debugging). The method will also receive parameters that indicate the cells where a path enters and exits the maze. In the figure these cells are the top-left and bottom-right ones, respectively. Thus, the initial cell in the example is M[0][0].

The backtracking algorithm carries out an exhaustive search for paths that start at the initial cell and arrive at the final cell. Having reached some particular cell in an intermediate step, the algorithm needs to analyze every possible path when advancing to a neighboring cell going upwards, downwards, rightwards, or leftwards. Since the final cell is in the bottom-right corner of the maze the algorithm can begin searching paths that start going downwards, then towards the right, subsequently upwards, and finally towards the left. For this particular order of search the method takes the steps shown in Figure 12.10(c). Observe that when arriving at an empty cell the method first tries to expand the path downwards. If it cannot advance it will continue trying to move towards the right, then upwards, and finally towards the left. If it cannot proceed in any of the four directions it must backtrack to a previous cell, and continue to search for other alternative paths. In the example the initial cell is at position (0, 0), corresponding to row 0 and column 0. The method will mark that cell as being part of the current path, and update M[0][0] to 'P'. The first move advances to position (1, 0), and also marks the corresponding cell with a 'P'. The method

![](img/b600ed831cda07dfedb629b85747f559_418_0.png)

![](img/b600ed831cda07dfedb629b85747f559_418_1.png)

- Free cell
- Wall
- Search progress
- Explored cell
- Cell in the final path

![](img/b600ed831cda07dfedb629b85747f559_418_2.png)

![](img/b600ed831cda07dfedb629b85747f559_418_3.png)

Figure 12.10 Problem of finding a path through a maze, and solution through backtracking when searching in a particular order.

![](img/b600ed831cda07dfedb629b85747f559_419_0.png)

![](img/b600ed831cda07dfedb629b85747f559_419_1.png)

Figure 12.11 Different paths through a maze, depending on the search order.

then tries to advance downwards, but hits a wall located at (2, 0). Since a path with that cell would not be valid, the algorithm continues by trying to advance to the right, which it can do since the cell at (1, 1) is empty. Eventually the path reaches the cell at (6, 0), where the method will also begin by trying to advance downwards. The path ends up advancing to the cell at (9, 0), where it hits a dead end. In that case, not only are there walls below and to the right, but going upwards is not allowed because the cell on top is already part of the path. Furthermore, going towards the left would mean exiting the limits of the maze. Since the algorithm cannot advance in any direction, it backtracks to the cell at (8, 0), where it has not yet tried to advanced towards the right, upwards, or leftwards. However, these possibilities are also not allowed. This also occurs when returning to the cell at (7, 0). After backtracking to the cell at (6, 0), it explores new paths that goes towards the right, after having exhaustively explored all of the possible paths going downwards. This process is repeated until the algorithm finds the exit cell. The solution is shown in (d), where the explored cells appear with a shaded background.

Backtracking algorithms can stop searching for solutions when they find the first one, or they can continue computing every solution. We will see an algorithm that halts as soon as it finds a path through the maze. In this regard, the order in which it examines the possible paths

![](img/b600ed831cda07dfedb629b85747f559_420_0.png)

Figure 12.12 Decomposition of the problem of finding a path through a maze.

can lead to different solutions, as illustrated in Figure 12.11. Observe that the explored cells are different in each case.

The solution to this problem is clearly not a permutation of cells. This can be seen, for instance, since the length of a path (i.e., a solution) is not fixed. Furthermore, although a path consists of a subset of cells, these appear ordered in a solution. Therefore, it is not appropriate to model a solution as a subset. Instead, we will use a matrix of characters to code a solution, where the cells in a particular path will be marked with a 'P' character. Thus, a partial solution will be the input maze that also contains a path from the initial cell to some other free cell. Having arrived at this last cell, the method has to consider including four candidate cells in the maze. Therefore, the problem can be decomposed recursively as shown in Figure 12.12, where r and c can denote a particular row and column, respectively. Every node of the recursion tree will have four possible children, which correspond to the four directions in which it is possible to advance. However, the algorithm will have to check that the new cell is free before expanding the path through a recursive call.

Listing 12.8 shows a possible implementation of a backtracking algorithm that solves the problem. Firstly, the parameters of the wrapper method are the initial maze, and four integers that indicate the coordinates of the entering (enter_row and enter_col) and exiting (exit_row and exit_col) cells. It also declares the list incr, which specifies the search directions. Each tuple (x, y) in the list indicates how to increment the column c and row r of a cell in order to advance to a neighboring one. In other words, the new cell would be (c + x, r + y). The order of
