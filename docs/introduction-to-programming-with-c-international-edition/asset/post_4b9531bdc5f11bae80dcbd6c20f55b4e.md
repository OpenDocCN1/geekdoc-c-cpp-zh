
### 12.27 (Largest block)

(Largest block) Given a square matrix with elements 0 or 1, write a program to find a maximum square submatrix whose elements are all 1s. Your program should prompt the user to enter the number of rows in the matrix and then the matrix and displays the location of the first element in the maximum square submatrix and the number of rows in the submatrix. Assume the maximum number of rows is 100. Here is a sample run:

```
Enter the number of rows for the matrix: 5
Enter the matrix row by row:
1 0 1 0 1
1 1 1 0 1
1 0 1 1 1
1 0 1 1 1
1 0 1 1 1
The maximum square submatrix is at (2, 2) with size 3
```

Your program should implement and use the following function to find the maximum square submatrix:

```
vector<int> findLargestBlock(const vector<vector<int>>& m)
```

The return value is a vector that consists of three values. The first two values are the row and column indices for the first element in the submatrix and the third value is the number of the rows in the submatrix.

### 12.28 (Smallest rows and columns)

(Smallest rows and columns) Revise Programming Exercise 8.14 using vectors. The program randomly fills in 0s and 1s into a 5 x 5 matrix, prints the matrix, and finds the rows and columns with the least 1s. Here is a sample run:

```
00110
00101
11100
11101
00101
The smallest row's index: 0, 1, 4
The smallest column's index: 3
```

### 12.29 (Latin square)

(Latin square) A Latin square is an n by n array filled with n different Latin letters, each occurring exactly once in each row and once in each column. Write a program that prompts the user to enter the number n and the array of characters, as shown in the sample output and check if the input array is a Latin square. The characters are the first n characters starting from A.

```
Enter number n: 4
Enter 4 rows of letters separated by spaces:
A B C D
B A D C
C D A B
D C A B
The input array is a Latin square
```

```
Enter number n: 3
Enter 3 rows of letters separated by spaces:
A F D
Wrong input: the letters must be from A to C
```

### 12.30 (Explore matrix)

Rewrite Programming Exercise 8.7 using vectors. The program prompts the user to enter the length of a square matrix, randomly fills in 0s and 1s into the matrix, prints the matrix, and finds the rows, columns, and diagonals with all 0s or 1s. Here is a sample run:

```
Enter the size for the matrix: 4 [Enter]
1111
0000
0100
1111
All 0s on row 1
All 1s on row 1, 3
No same numbers on a column
No same numbers on the major diagonal
No same numbers on the subdiagonal
```

### 12.31 (Intersection)

Write a function that returns the intersection of two vectors using the following header:

```
template<typename T>
vector<T> intersect(const vector<T>& v1, const vector<T>& v2)
```

The intersection of two vectors contains the common elements that appear in both vectors. For example, the intersection of two vectors {2, 3, 1, 5} and {3, 4, 5} is {3, 5}. Write a test program that prompts the user to enter two vectors, each with five strings, and displays their intersection. Here is a sample run:

```
Enter five strings for vector1:
Atlanta Dallas Chicago Boston Denver [Enter]
Enter five strings for vector2:
Dallas Tampa Miami Boston Richmond [Enter]
The common strings are Dallas Boston
```

### 12.32 (Remove duplicates)

Write a function that removes the duplicate elements from a vector using the following header:

```
template<typename T>
void removeDuplicate(vector<T>& v)
```

Write a test program that prompts the user to enter 10 integers to a vector and displays the distinct integers. Here is a sample run:

```
Enter ten integers: 34 5 3 5 6 3 4 33 2 2 [Enter]
The distinct integers are 34 5 3 6 4 33 2
```

### 12.33 (Area of a polygon)

Revise Programming Exercise 7.29 to prompt the user to enter the number of points in a convex polygon, then enter the points clockwise, and display the area of the polygon. Here is a sample run of the program:

```
Enter the number of the points: 7 [Enter]
Enter the coordinates of the points:
-12 0 -8.5 10 0 11.4 5.5 7.8 6 -5.5 0 -7 -3.5 -3.5 [Enter]
The total area is 250.075
```

### 12.34 (Subtraction quiz)

Rewrite Listing 5.1 RepeatSubtractionQuiz.cpp to alert the user if a same answer is entered again. Hint: use a vector to store answers. Here is a sample run:

```
What is 4 - 3? 4 <Enter>
Wrong answer. Try again. What is 4 - 3? 5 <Enter>
Wrong answer. Try again. What is 4 - 3? 4 <Enter>
You already entered 4
Wrong answer. Try again. What is 4 - 3? 1 <Enter>
You got it!
```

### 12.35 (Algebra: perfect square)

Write a program that prompts the user to enter an integer m and find the smallest integer n such that m * n is a perfect square. (Hint: Store all smallest factors of m into a vector. n is the product of the factors that appear an odd number of times in the vector. For example, consider m = 90, store the factors 2, 3, 3, 5 in a vector. 2 and 5 appear an odd number of times in the vector. So, n is 10.) Here are sample runs:

```
Enter an integer m: 1500 <Enter>
The smallest number n for m * n to be a perfect square is 15
m * n is 22500
```

```
Enter an integer m: 63 <Enter>
The smallest number n for m * n to be a perfect square is 7
m * n is 441
```

### 12.36 (Game: connect four)

Rewrite the Connect Four game in Programming Exercise 8.22 using vectors.

## FILE INPUT AND OUTPUT

### Objectives

- To use `ofstream` for output (§13.2.1) and `ifstream` for input (§13.2.2).
- To test whether a file exists (§13.2.3).
- To test the end of a file (§13.2.4).
- To let the user enter a file name (§13.2.5).
- To write data in a desired format (§13.3).
- To read and write data using the `getline`, `get`, and `put` functions (§13.4).
- To use an `fstream` object to read and write data (§13.5).
- To open a file with specified modes (§13.5).
- To use the `eof()`, `fail()`, `bad()`, and `good()` functions to test stream states (§13.6).
- To understand the difference between text I/O and binary I/O (§13.7).
- To write binary data using the `write` function (§13.7.1).
- To read binary data using the `read` function (§13.7.2).
- To cast primitive type values and objects to byte arrays using the `reinterpret_cast` operator (§13.7).
- To read/write arrays and objects (§§13.7.3–13.7.4).
- To use the `seekp` and `seekg` functions to move the file pointers for random file access (§13.8).
- To open a file for both input and output to update files (§13.9).

## 13.1 Introduction

You can read/write data from/to a file using the functions in the ifstream, ofstream, and fstream classes.

Data stored in variables, arrays, and objects are temporary; they are lost when the program terminates. To store the data created in a program permanently, you must save them in a file on a permanent storage medium, such as a disk. The file can be transported and can be read later by other programs. Section 4.11, “Simple File Input and Output,” introduced simple text I/O involving numeric values. This chapter introduces I/O in detail.

C++ provides the ifstream, ofstream, and fstream classes for processing and manipulating files. These classes are defined in the <fstream> header file. The ifstream class is for reading data from a file, the ofstream class is for writing data to a file, and the fstream class can be used for reading and writing data in a file.

C++ uses the term stream to describe a flow of data. If it flows to your program, the stream is called an input stream. If it flows out from your program, it is called an output stream. C++ uses objects to read/write a stream of data. For convenience, an input object is called an input stream and an output object is called an output stream.

You have already used the input stream and output stream in your programs. cin (console input) is a predefined object for reading input from the keyboard, and cout (console output) is a predefined object for outputting characters to the console. These two objects are defined in the <iostream> header file. In this chapter, you will learn how to read/write data from/to files.

## 13.2 Text I/O

Data in a text file can be read by a text editor.

This section demonstrates how to perform simple text input and output.

Every file is placed in a directory in the file system. An absolute file name contains a file name with its complete path and drive letter. For example, c:\examples\scores.txt is the absolute file name for the file scores.txt on the Windows operating system. Here c:\example is referred to as the directory path for the file. Absolute file names are machine dependent. On UNIX, the absolute file name may be /home/liang/example/scores.txt, where /home/liang/example is the directory path for the file scores.txt.

A relative file name is relative to its current working directory. The complete directory path for a relative file name is omitted. For example, scores.txt is a relative file name. If its current working directory is c:\example, the absolute file name would be c:\examples\scores.txt.

### 13.2.1 Writing Data to a File

The ofstream class can be used to write primitive data-type values, arrays, strings, and objects to a text file. Listing 13.1 demonstrates how to write data. The program creates an instance of ofstream and writes two lines to the file scores.txt. Each line consists of first name (a string), middle name initial (a character), last name (a string), and score (an integer).

### LISTING 13.1 TextFileOutput.cpp

```
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
```
