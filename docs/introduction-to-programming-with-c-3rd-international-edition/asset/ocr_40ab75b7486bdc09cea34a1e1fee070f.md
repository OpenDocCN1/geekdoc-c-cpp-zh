*8.2 (Sum the major diagonal in a matrix) Write a function that sums all the double values in the major diagonal in an n × n matrix of double values using the following header:

```
const int SIZE = 4;
double sumMajorDiagonal(const double m[][SIZE]);
```

Write a test program that reads a 4-by-4 matrix and displays the sum of all its elements on the major diagonal. Here is a sample run:

```
Enter a 4-by-4 matrix row by row:
1 2 3 4 <Enter>
5 6 7 8 <Enter>
9 10 11 12 <Enter>
13 14 15 16 <Enter>
Sum of the elements in the major diagonal is 34
```

![](bbox=[0.755, 0.228, 0.8, 0.26])

*8.3 (Sort and display students) Rewrite Listing 8.2, GradeExam.cpp, to sort students in reverse order and display only those having more than six correct answers.

*8.4 (Compute total marks for each student) Suppose the marks obtained by all students are stored in a two-dimensional array. Each row records a student's marks for five tests. For example, the following array stores the test marks for eight students. Write a program that displays students and the total marks they obtained in five tests, in decreasing order of the total marks.

| | T1 | T2 | T3 | T4 | T5 |
|---|---|---|---|---|---|
| Student 0 | 12 | 14 | 13 | 14 | 15 |
| Student 1 | 17 | 13 | 14 | 13 | 13 |
| Student 2 | 13 | 13 | 14 | 13 | 13 |
| Student 3 | 19 | 13 | 14 | 17 | 13 |
| Student 4 | 13 | 15 | 14 | 13 | 16 |
| Student 5 | 13 | 14 | 14 | 16 | 16 |
| Student 6 | 13 | 17 | 14 | 18 | 13 |
| Student 7 | 16 | 13 | 15 | 19 | 12 |

8.5 (Algebra: add two matrices) Write a function to add two matrices a and b and save the result in c.

![](bbox=[0.178, 0.753, 0.755, 0.813])

The header of the function is

```
const int N = 3;
void addMatrix(const double a[][N],
const double b[][N], double c[][N]);
```