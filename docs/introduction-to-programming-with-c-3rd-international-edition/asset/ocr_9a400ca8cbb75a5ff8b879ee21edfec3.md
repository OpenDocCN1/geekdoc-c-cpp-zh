How do you locate all the cells in the same box? For any grid[i][j], the starting cell of the 3 x 3 box that contains it is grid[(i / 3) * 3][(j / 3) * 3], as illustrated in Figure 8.6.

![](bbox=[0.26, 0.16, 0.75, 0.33])

For any grid[i][j] in this 3 x 3 box, its starting cell is grid[3*(i/3)] [3*(j/3)] (i.e., grid[0][6]). For example, grid[0][8], i = 0 and j = 8, 3*(i/3) = 0 and 3*(j/3) = 6.

For any grid[i][j] in this 3 x 3 box, its starting cell is grid[3*(i/3)] [3*(j/3)] (i.e., grid[6][3]). For example, grid[3][0] = 8 and j = 5, 3*(i/3) = 6 and 3*(j/3) = 3.

# FIGURE 8.6 The location of the first cell in a 3 x 3 box determines the locations of other cells in the box.

With this observation, you can easily identify all the cells in the box. Suppose grid[r][c] is the starting cell of a 3 x 3 box, the cells in the box can be traversed in a nested loop as follows:

```
```cpp
// Get all cells in a 3 by 3 box starting at grid[r][c]
for (int row = r; row < r + 3; row++)
    for (int col = c; col < c + 3; col++)
        // grid[row][col] is in the box
```
```

It is cumbersome to enter 81 numbers from the keyboard. You may store the input in a file, say CheckSudokuSolution.txt (see www.cs.armstrong.edu/liang/data/CheckSudokuSolution.txt), and compile and run the program using the following command:

```
```bash
g++ CheckSudokuSolution.cpp -o CheckSudokuSolution.exe
CheckSudokuSolution.exe < CheckSudokuSolution.txt
```
```

# 8.8 Multidimensional Arrays

Key Point You can create an array of any dimension in C++.

In the preceding section, you used a two-dimensional array to represent a matrix or a table. Occasionally, you will need to represent n-dimensional data structures. In C++, you can create n-dimensional arrays for any integer n.

Declaring a two-dimensional array can be generalized to declaring an n-dimensional array for n >= 3. For example, you may use a three-dimensional array to store exam scores for a class of six students with five exams and each exam has two parts (multiple-choice and essay). The following syntax declares a three-dimensional array variable scores.

```
```cpp
double scores[6][5][2];
```
```

You can also use the short-hand notation to create and initialize the array as follows:

```
```cpp
double scores[6][5][2] = {
    {{7.5, 20.5}, {9.0, 22.5}, {(15, 33.5}, {13, 21.5}, {(15, 2.5)},
    {{4.5, 21.5}, {9.0, 22.5}, {(13, 34.5}, {12, 20.5}, {(14, 9.5)},
```
```