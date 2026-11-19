
To find a solution for the puzzle is to replace 0 in the grid with appropriate numbers between 1 and 9. For the solution in Figure 8.3b, the grid should be as shown in Figure 8.5.

```
A solution grid is
{{
{5, 3, 4, 6, 7, 8, 9, 1, 2},
{6, 7, 2, 1, 9, 5, 3, 4, 8},
{1, 9, 8, 3, 4, 2, 5, 6, 7},
{8, 5, 9, 7, 6, 1, 4, 2, 3},
{4, 2, 6, 8, 5, 3, 7, 9, 1},
{7, 1, 3, 9, 2, 4, 8, 5, 6},
{9, 6, 1, 5, 3, 7, 2, 8, 4},
{2, 8, 7, 4, 1, 9, 6, 3, 5},
{3, 4, 5, 2, 8, 6, 1, 7, 9},
}};
```

FIGURE 8.5 A solution is stored in grid.

Suppose a solution to a Sudoku puzzle is found, how do you check if the solution is correct? Here are two approaches:

- One way to check it is to see if every row has numbers from 1 to 9, every column has numbers from 1 to 9, and every small box has numbers from 1 to 9.
- The other way is to check each cell. Each cell must be a number from 1 to 9 and the cell is unique on every row, every column, and every small box.

Listing 8.4 gives a program that prompts the user to enter a solution and program reports true if the solution is valid. We use the second approach in the program to check whether the solution is correct.

LISTING 8.4 CheckSudokuSolution.cpp

```cpp
#include <iostream>
using namespace std;

void readASolution(int grid[][9]);
bool isValid(const int grid[][9]);
bool isValid(int i, int j, const int grid[][9]);

int main()
{
  // Read a Sudoku puzzle
  int grid[9][9];
  readASolution(grid);

  cout << (isValid(grid) ? "Valid solution" : "Invalid solution");

  return 0;
}

// Read a Sudoku puzzle from the keyboard
void readASolution(int grid[][9])
{
  cout << "Enter a Sudoku puzzle:" << endl;
  for (int i = 0; i < 9; i++)
    for (int j = 0; j < 9; j++)
      cin >> grid[i][j];
}

// Check whether the fixed cells are valid in the grid
bool isValid(const int grid[][9])
{
    for (int i = 0; i < 9; i++)
        for (int j = 0; j < 9; j++)
            if (grid[i][j] < 1 || grid[i][j] > 9 ||
                !isValid(i, j, grid))
                return false;

    return true; // The fixed cells are valid
}

// Check whether grid[i][j] is valid in the grid
bool isValid(int i, int j, const int grid[][9])
{
    // Check whether grid[i][j] is valid at the i's row
    for (int column = 0; column < 9; column++)
        if (column != j && grid[i][column] == grid[i][j])
            return false;

    // Check whether grid[i][j] is valid at the j's column
    for (int row = 0; row < 9; row++)
        if (row != i && grid[row][j] == grid[i][j])
            return false;

    // Check whether grid[i][j] is valid in the 3-by-3 box
    for (int row = (i / 3) * 3; row < (i / 3) * 3 + 3; row++)
        for (int col = (j / 3) * 3; col < (j / 3) * 3 + 3; col++)
            if (row != i && col != j && grid[row][col] == grid[i][j])
                return false;

    return true; // The current value at grid[i][j] is valid
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_345_0.png)

The program invokes the readASolution(grid) function (line 12) to read a Sudoku solution into a two-dimensional array representing a Sudoku grid.

The isValid(grid) function checks whether the values in the grid are valid. It checks whether each value is between 1 and 9 and each value is valid in the grid (lines 31–35).

The isValid(i, j, grid) function checks whether the value at grid[i][j] is valid. It checks whether grid[i][j] appears more than once at row i (lines 44–46), at column j (lines 49–51), and in the 3 × 3 box (lines 54–57).

How do you locate all the cells in the same box? For any grid[i][j], the starting cell of the 3 x 3 box that contains it is grid[(i / 3) * 3][(j / 3) * 3], as illustrated in Figure 8.6.

![](img/ee1edca5e149dc7b6a059a942086b278_346_0.png)

For any grid[i][j] in this 3 x 3 box, its starting cell is grid[3*(i/3)][3*(j/3)] (i.e., grid[0][6]). For example, grid[0][8], i = 0 and j = 8, 3*(i/3) = 0 and 3*(j/3) = 6.

For any grid[i][j] in this 3 x 3 box, its starting cell is grid[3*(i/3)][3*(j/3)] (i.e., grid[6][3]). For example, grid[3][0] = 8 and j = 5, 3*(i/3) = 6 and 3*(j/3) = 3.

FIGURE 8.6 The location of the first cell in a 3 x 3 box determines the locations of other cells in the box.

With this observation, you can easily identify all the cells in the box. Suppose grid[r][c] is the starting cell of a 3 x 3 box, the cells in the box can be traversed in a nested loop as follows:

```cpp
// Get all cells in a 3 by 3 box starting at grid[r][c]
for (int row = r; row < r + 3; row++)
    for (int col = c; col < c + 3; col++)
        // grid[row][col] is in the box
```

It is cumbersome to enter 81 numbers from the keyboard. You may store the input in a file, say CheckSudokuSolution.txt (see www.cs.armstrong.edu/liang/data/CheckSudokuSolution.txt), and compile and run the program using the following command:

```bash
g++ CheckSudokuSolution.cpp -o CheckSudokuSolution.exe
CheckSudokuSolution.exe < CheckSudokuSolution.txt
```

## 8.8 Multidimensional Arrays

Key Point You can create an array of any dimension in C++.

In the preceding section, you used a two-dimensional array to represent a matrix or a table. Occasionally, you will need to represent n-dimensional data structures. In C++, you can create n-dimensional arrays for any integer n.

Declaring a two-dimensional array can be generalized to declaring an n-dimensional array for n >= 3. For example, you may use a three-dimensional array to store exam scores for a class of six students with five exams and each exam has two parts (multiple-choice and essay). The following syntax declares a three-dimensional array variable scores.

```cpp
double scores[6][5][2];
```

You can also use the short-hand notation to create and initialize the array as follows:

```cpp
double scores[6][5][2] = {
    {{7.5, 20.5}, {9.0, 22.5}, {15, 33.5}, {13, 21.5}, {15, 2.5}},
    {{4.5, 21.5}, {9.0, 22.5}, {13, 34.5}, {12, 20.5}, {14, 9.5}},
    {{6.5, 30.5}, {9.4, 10.5}, {11, 33.5}, {11, 23.5}, {10, 2.5}},
    {{6.5, 23.5}, {9.4, 32.5}, {13, 34.5}, {11, 20.5}, {16, 7.5}},
    {{8.5, 26.5}, {9.4, 52.5}, {13, 36.5}, {13, 24.5}, {16, 2.5}},
    {{9.5, 20.5}, {9.4, 42.5}, {13, 31.5}, {12, 20.5}, {16, 6.5}}
};
```

scores[0][1][0] refers to the multiple-choice score for the first student’s second exam, which is 9.0. scores[0][1][1] refers to the essay score for the first student’s second exam, which is 22.5. This is depicted in the following figure:

![](img/ee1edca5e149dc7b6a059a942086b278_347_0.png)

### 8.8.1 Problem: Daily Temperature and Humidity

Suppose a meteorology station records the temperature and humidity at each hour of every day and stores the data for the past 10 days in a text file named weather.txt (see www.cs.armstrong.edu/liang/data/Weather.txt). Each line of the file consists of four numbers that indicate the day, hour, temperature, and humidity. The contents of the file may appear as in (a):

| Day | Hour | Temperature | Humidity | Day | Hour | Temperature | Humidity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 76.4 | 0.92 | 10 | 24 | 98.7 | 0.74 |
| 1 | 2 | 77.7 | 0.93 | 1 | 2 | 77.7 | 0.93 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 10 | 23 | 97.7 | 0.71 | 10 | 23 | 97.7 | 0.71 |
| 10 | 24 | 98.7 | 0.74 | 1 | 1 | 76.4 | 0.92 |

Note that the lines in the file are not necessary in order. For example, the file may appear as shown in (b).

Your task is to write a program that calculates the average daily temperature and humidity for the 10 days. You can use the input redirection to read the data from the file and store them in a three-dimensional array, named data. The first index of data in the range from 0 to 9 represents 10 days, the second index from 0 to 23 represents 24 hours, and the third index from 0 to 1 represents temperature and humidity, respectively. Note that the days are numbered from 1 to 10 and hours are numbered from 1 to 24 in the file. Since the array index starts from 0, data[0][0][0] stores the temperature in day 1 at hour 1 and data[9][23][1] stores the humidity in day 10 at hour 24.
The program is given in Listing 8.5.

LISTING 8.5 Weather.cpp

```cpp
#include <iostream>
using namespace std;

int main()
{
```
