![](bbox=[0.15, 0.1, 0.85, 0.25])

Figure 7.1 Swamp traversal problem.

composed of square patches, and an initial row r. The entries of the matrix (a_ij) can only take two values that indicate if a patch in the swamp corresponds to dry land or water. The goal is to determine if it is possible to find a path through a swamp, from left to right, by starting at a particular given patch on its left-hand side (a_r0), according to the following rules (see Figure 7.1(a)):

+   - A path through the swamp can only traverse patches of dry land.
+   - When advancing it is only possible to move towards the right, and to a new patch that is adjacent to the old one. In other words, when standing at patch a_ij, the next patch in the path can only be either a_{i-1,j+1}, a_{i,j+1}, or a_{i+1,j+1}. Note that it is not possible to move vertically.
+   - The path cannot cross the bottom and top boundaries of the swamp.
+   - The path can finish at any dry patch of land on the right extreme of the swamp.

Figure 7.1(b) shows a path through a swamp where patches of dry land and water are represented through light and dark squares, respectively.

We can assume that the size of the problem is the width of the swamp (m). In a first base case the method can return False trivially if r is not a valid row, according to the boundaries of the swamp (r < 0 or r >= n), or if the initial patch a_r0 is water (note that this last condition would not be necessary if we impose a precondition on the inputs that forces that first patch to be dry land). Otherwise, the function can return True if the width of the swamp is only 1 (it will have already checked that the patch corresponds to dry land in the previous base case).