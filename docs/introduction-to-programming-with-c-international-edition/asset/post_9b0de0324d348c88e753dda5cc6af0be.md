
```cpp
const int NUMBER_OF_DAYS = 10;
const int NUMBER_OF_HOURS = 24;
double data[NUMBER_OF_DAYS][NUMBER_OF_HOURS][2];
// Read input using input redirection from a file
int day, hour;
double temperature, humidity;
for (int k = 0; k < NUMBER_OF_DAYS * NUMBER_OF_HOURS; k++)
{
    cin >> day >> hour >> temperature >> humidity;
    data[day - 1][hour - 1][0] = temperature;
    data[day - 1][hour - 1][1] = humidity;
}
// Find the average daily temperature and humidity
for (int i = 0; i < NUMBER_OF_DAYS; i++)
{
    double dailyTemperatureTotal = 0, dailyHumidityTotal = 0;
    for (int j = 0; j < NUMBER_OF_HOURS; j++)
    {
        dailyTemperatureTotal += data[i][j][0];
        dailyHumidityTotal += data[i][j][1];
    }
}
// Display result
cout << "Day " << i << " 's average temperature is "
     << dailyTemperatureTotal / NUMBER_OF_HOURS << endl;
cout << "Day " << i << " 's average humidity is "
     << dailyHumidityTotal / NUMBER_OF_HOURS << endl;
}
return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_348_0.png)

You can use the following command to compile the program:

```
g++ Weather.cpp -o Weather
```

Use the following command to run the program:

```
Weather.exe < Weather.txt
```

A three-dimensional array data is declared in line 8. The loop in lines 13–18 reads the input to the array. You could enter the input from the keyboard, but it would be awkward. For convenience, we store the data in a file and use the input redirection to read the data from the file. The loop in lines 24–28 adds all temperatures for each hour in a day to dailyTemperatureTotal and all humidity for each hour to dailyHumidityTotal. The average daily temperature and humidity are displayed in lines 31–34.

### 8.8.2 Problem: Guessing Birthdays

Listing 4.4, GuessBirthday.cpp, gives a program that guesses a birthday. The program can be simplified by storing numbers in five sets in a three-dimensional array and prompting the user for the answers using a loop, as shown in Listing 8.6.

### LISTING 8.6 GuessBirthdayUsingArray.cpp

```
1 #include <iostream>
2 #include <cstdlib>
3 using namespace std;
4
5 int main()
6 {
7    int day = 0; // Day to be determined
8    char answer;
9
10   int dates[5][4][4] = {
11      {{ 1, 3, 5, 7},
12       { 9, 11, 13, 15},
13       {17, 19, 21, 23},
14       {25, 27, 29, 31}},
15      {{ 2, 3, 6, 7},
16       {10, 11, 14, 15},
17       {18, 19, 22, 23},
18       {26, 27, 30, 31}},
19      {{ 4, 5, 6, 7},
20       {12, 13, 14, 15},
21       {20, 21, 22, 23},
22       {28, 29, 30, 31}},
23      {{ 8, 9, 10, 11},
24       {12, 13, 14, 15},
25       {24, 25, 26, 27},
26       {28, 29, 30, 31}},
27      {{16, 17, 18, 19},
28       {20, 21, 22, 23},
29       {24, 25, 26, 27},
30       {28, 29, 30, 31}}};
31
32   for (int i = 0; i < 5; i++)
33   {
34      cout << "Is your birthday in Set" << (i + 1) << "?" << endl;
35      for (int j = 0; j < 4; j++)
36      {
37         for (int k = 0; k < 4; k++)
38            cout << setw(3) << dates[i][j][k] << " ";
39         cout << endl;
40      }
41      cout << "\nEnter N/n for No and Y/y for Yes: ";
42      cin >> answer;
43      if (answer == 'Y' || answer == 'y')
44         day += dates[1][0][0];
45   }
46
47   cout << "Your birthday is " << day << endl;
48
49   return 0;
50 }
```

A three-dimensional array dates is created in lines 10–30. This array stores five sets of numbers. Each set is a 4-by-4 two-dimensional array. The loop starting from line 32 displays the numbers in each set and prompts the user to answer whether the day is in the set (lines 37–38). If it is, the first number (dates[i][0][0]) in the set is added to variable day (line 44).

### 8.7 Declare and create a 4 × 6 × 5 int array.

## CHAPTER SUMMARY

- 1. A two-dimensional array can be used to store a table.
- 2. A two-dimensional array can be created using the syntax: elementType arrayName [ROW_SIZE][COLUMN_SIZE].
- 3. Each element in a two-dimensional array is represented using the syntax: arrayName [rowIndex][columnIndex].
- 4. You can create and initialize a two-dimensional array using an array initializer with the syntax: elementType arrayName[][COLUMN_SIZE] = {{row values}, ..., {row values}}.
- 5. You can pass a two-dimensional array to a function; however, C++ requires that the column size be specified in the function declaration.
- 6. You can use arrays of arrays to form multidimensional arrays. For example, a three-dimensional array is declared as an array of arrays using the syntax elementType arrayName[size1][size2][size3].

## Quiz

Answer the quiz for this chapter online at www.cs.armstrong.edu/liang/cpp3e/quiz.html.

## PROGRAMMING EXERCISES

### Sections 8.2–8.5

- *8.1 (Sum elements column by columns) Write a function that returns the sum of all the elements in a specified column in a matrix using the following header:

```
const int SIZE = 4;
double sumColumn(const double m[][SIZE], int rowSize,
int colIndex);
```

Write a test program that reads a 3-by-4 matrix and displays the sum of each column. Here is a sample run:

![](img/a3e51f581794c1a71fc8822a36605679_350_0.png)

- *8.2 (Sum the major diagonal in a matrix) Write a function that sums all the double values in the major diagonal in an n × n matrix of double values using the following header:

```
const int SIZE = 4;
double sumMajorDiagonal(const double m[][SIZE]);
```

Write a test program that reads a 4-by-4 matrix and displays the sum of all its elements on the major diagonal. Here is a sample run:

Enter a 4-by-4 matrix row by row:
1 2 3 4 <Enter>
5 6 7 8 <Enter>
9 10 11 12 <Enter>
13 14 15 16 <Enter>
Sum of the elements in the major diagonal is 34

- *8.3 (Sort and display students) Rewrite Listing 8.2, GradeExam.cpp, to sort students in reverse order and display only those having more than six correct answers.

- *8.4 (Compute total marks for each student) Suppose the marks obtained by all students are stored in a two-dimensional array. Each row records a student's marks for five tests. For example, the following array stores the test marks for eight students. Write a program that displays students and the total marks they obtained in five tests, in decreasing order of the total marks.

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

- 8.5 (Algebra: add two matrices) Write a function to add two matrices a and b and save the result in c.

![](img/a3e51f581794c1a71fc8822a36605679_351_0.png)

The header of the function is

```
const int N = 3;
void addMatrix(const double a[][N],
const double b[][N], double c[][N]);
```

Each element cij = aij + bij. Write a test program that prompts the user to enter two 3 x 3 matrices and displays their addition. Here is a sample run:

```
Enter matrix1: 1 2 3 4 5 6 7 8 9
Enter matrix2: 0 2 4 1 4 5 2 1 1 4 3 5 2
The addition of the matrices is
1 2 3   0 2 4   1 4 7
4 5 6 + 1 4 5 2.2 = 5 9 5 8.2
7 8 9   1 1 4 3 5.2 8.1 12.3 14.2
```

- 8.6. (Financial application: compute tax)

Rewrite Listing 3.3, ComputeTax.cpp, using arrays. For each filing status, there are six tax rates. Each tax rate is applied to a certain amount of taxable income. For example, from the taxable income of $400,000 for a single filer, $8,350 is taxed at 10%, (33,950-8350) at 15%, (82,250–33,950) at 25%, (171,550–82,550) at 28%, (372,550–82,250) at 33%, and (400,000–372,950) at 36%. The six rates are the same for all filing statuses, which can be represented in the following array:

```
double rates[] = {0.10, 0.15, 0.25, 0.28, 0.33, 0.36};
```

The brackets for each rate for all the filing statuses can be represented in a two-dimensional array as follows:

```
int brackets[4][5] =
{
{8350, 33950, 82250, 171550, 372950}, // Single filer
{16700, 67900, 137050, 208850, 372950}, // Married jointly
// or qualifying
{8350, 33950, 68525, 104425, 186475}, // Married separately
{11950, 45500, 117450, 190200, 372950}, // Head of household
};
```

Suppose the taxable income is $400,000 for single filers. The tax can be computed as follows:

```
tax = brackets[0][0] * rates[0] +
(brackets[0][1] - brackets[0][0]) * rates[1] +
(brackets[0][2] - brackets[0][1]) * rates[2] +
(brackets[0][3] - brackets[0][2]) * rates[3] +
(brackets[0][4] - brackets[0][3]) * rates[4] +
(400000 - brackets[0][4]) * rates[5];
```

- 8.7. (Explore matrix)

Write a program that randomly fills in 0s and 1s into a 4-by-4 square matrix, prints the matrix, and finds the rows, columns, and diagonals with all 0s or 1s. Here is a sample run of the program:

```
0111
0000
0100
1111
All 0's on row 1
All 1's on row 3
No same numbers on a column
No same numbers on the major diagonal
No same numbers on the sub-diagonal
```
