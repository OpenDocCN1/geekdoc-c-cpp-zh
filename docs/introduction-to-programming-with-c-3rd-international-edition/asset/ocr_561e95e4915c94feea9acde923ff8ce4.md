```
||||||||
||||||||
|R|
------------------------
Drop a yellow disk at column (0-6): 3 [Enter]
||||||||
||||||||
|R| |Y|
...
...
Drop a yellow disk at column (0-6): 6 [Enter]
||||||||
  |R|
  |Y|RY|Y|
  |R|Y|Y|Y|R|
R|Y|R|Y|R|R|R|
------------------------
The yellow player won
```

*8.23 (Central city) Given a set of cities, the central point is the city that has the shortest total distance to all other cities. Write a program that prompts the user to enter the number of cities and the locations of the cities (coordinates), and finds the central city and its total distance to all other cities. Assume that the maximum number of cities is 20.

```
Enter the number of cities: 5 [Enter]
Enter the coordinates of the cities: 2.5 5 5.1 3 1 9 5 4 54 5.5 2.1 [Enter]
The central city is at (2.5, 5.0)
The total distance to all other cities is 60.81
```

*8.24 (Transpose of a matrix) Write a program that inputs a matrix and displays the transpose of that matrix. A transpose of a matrix is obtained by converting all the rows of a given matrix into columns and vice versa.

*8.25 (Markov matrix) An n x n matrix is called a positive Markov matrix, if each element is positive and the sum of the elements in each column is 1. Write the following function to check whether a matrix is a Markov matrix:

const int SIZE = 3;
bool isMarkovMatrix(const double m[][SIZE]);