# **12.27 (Largest block) Given a square matrix with elements 0 or 1, write a program to find a maximum square submatrix whose elements are all 1s. Your program should prompt the user to enter the number of rows in the matrix and then the matrix and displays the location of the first element in the maximum square submatrix and the number of rows in the submatrix. Assume the maximum number of rows is 100. Here is a sample run:**

Enter the number of rows for the matrix: 5
Enter the matrix row by row:
1 0 1 0 1
1 1 1 0 1
1 0 1 1 1
1 0 1 1 1
1 0 1 1 1
The maximum square submatrix is at (2, 2) with size 3

Your program should implement and use the following function to find the maximum square submatrix:
`vector<int> findLargestBlock(const vector<vector<int>>& m)`
The return value is a vector that consists of three values. The first two values are the row and column indices for the first element in the submatrix and the third value is the number of the rows in the submatrix.

# **12.28 (Smallest rows and columns) Rewrite Programming Exercise 8.14 using vectors. The program randomly fills in 0s and 1s into a 5 x 5 matrix, prints the matrix, and finds the rows and columns with the least 1s. Here is a sample run:**

00110
00101
11100
11001
00101
The smallest row's index: 0, 1, 4
The smallest column's index: 3

# **12.29 (Latin square) A Latin square is an n by n array filled with n different Latin letters, each occurring exactly once in each row and once in each column. Write a program that prompts the user to enter the number n and the array of characters, as shown in the sample output and check if the input array is a Latin square. The characters are the first n characters starting from A.**

Enter number n: 4
Enter 4 rows of letters separated by spaces:
A B C D
B A D C
C D A B
D C A B
The input array is a Latin square

Enter number n: 3
Enter 3 rows of letters separated by spaces:
A F D
Wrong input: the letters must be from A to C