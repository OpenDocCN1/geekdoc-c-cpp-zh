Each state can also be represented using a binary number. For example, the preceding matrices correspond to the numbers

```
000010000 101001100 110100001 101110100 100111110
```

The total number of possibilities is 512. So you can use decimal numbers 0, 1, 2, 3, ..., and 511 to represent all states of the matrix. Write a program that prompts the user to enter a number between 0 and 511 and displays the corresponding matrix with characters H and T. Here is a sample run:

```
Enter a number between 0 and 511: 7
H H H
H H H
T T T
```

The user entered 7, which corresponds to 000000111. Since 0 stands for H and 1 for T, the output is correct.

![](bbox=[0.07, 0.38, 0.18, 0.44])

# *8.12 (Points nearest to each other) Listing 8.3, FindNearestPoints.cpp, is a program that finds two points in a two-dimensional space nearest to each other. Revise the program so that it finds two points in a three-dimensional space nearest to other. Use a two-dimensional array to represent the points. Test the program using the following points:

```
double points[][3] = {{-1, 0, 3}, {-1, -1, -1}, {4, 1, 1},
{2, 0.5, 9}, {3.5, 2, -1}, {3, 1.5, 3}, {-1.5, 4, 2},
{5.5, 4, -0.5}};
```

The formula for computing the distance between two points (x1, y1, z1) and (x2, y2, z2) is sqrt((x2 - x1)^2 + (y2 - y1)^2 + (z2 - z1)^2).

# *8.13 (Sort two-dimensional array in reverse order) Write a function to sort a two-dimensional array in reverse order using following header:

```
void reverseSort(int m[][2], int numberOfRows)
```

The function performs a sort primarily on the first element in the rows and then secondarily on the second element in the rows if the first elements are equal. For example, the array {[9, 7], {6, 12}, {9, 10}, {6, 7}, {6, 6}, {9, 6]} will be sorted to {[9, 10], {9, 7}, {9, 6}, {6, 12}, {6, 7}, {6, 6}}. Write a test program that prompts the user to enter 12 points, invokes this function, and displays the sorted points.

# *8.14 (Smallest row and column) Write a program that randomly fills in 0s and 1s into a 6 x 6 matrix, prints the matrix, and finds the first row and first column with the least 1s. Here is a sample run of the program:

```
1 1 0 1 0 1
1 1 0 1 1 1
1 0 0 0 1 0
1 1 1 1 1 0
1 1 0 1 0 1
1 0 0 1 0 0
The smallest row's index: 2
The smallest column's index: 2
```