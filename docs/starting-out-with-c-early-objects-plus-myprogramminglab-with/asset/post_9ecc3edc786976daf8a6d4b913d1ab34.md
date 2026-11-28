
## Program 8-19 (continued)

## Program Output

## Quarterly Sales by Division

```
Division 1, Quarter 1: $31569.45
Division 1, Quarter 2: $29654.23
Division 1, Quarter 3: $32982.54
Division 1, Quarter 4: $39651.21

Division 2, Quarter 1: $56321.02
Division 2, Quarter 2: $54128.63
Division 2, Quarter 3: $41235.85
Division 2, Quarter 4: $54652.33

Division 3, Quarter 1: $29654.35
Division 3, Quarter 2: $28963.32
Division 3, Quarter 3: $25353.55
Division 3, Quarter 4: $32615.88

The total sales for the company are: $456782.34
```

As with one-dimensional arrays, two-dimensional arrays can be initialized when they are created. When initializing a two-dimensional array, it helps to enclose each row's initialization list in a set of braces. Here is an example:

```
int hours[3][2] = {{8, 5}, {7, 9}, {6, 3}};
```

The same statement could also be written as

```
int hours[3][2] = {{8, 5},
                       {7, 9},
                       {6, 3}};
```

In either case, the values are assigned to hours in the following manner:

- hours[0][0] is set to 8
- hours[0][1] is set to 5
- hours[1][0] is set to 7
- hours[1][1] is set to 9
- hours[2][0] is set to 6
- hours[2][1] is set to 3

Figure 8-15 illustrates the initialization.

## Figure 8-15

| | Column 0 | Column 1 |
|---|---|---|
| Row 0 | 8 | 5 |
| Row 1 | 7 | 9 |
| Row 2 | 6 | 3 |

The extra braces that enclose each row's initialization list are optional. The following statements both perform the same initialization:

```
int hours[3][2] = {{8, 5}, {7, 9}, {6, 3}};
```

```
int hours[3][2] = {8, 5, 7, 9, 6, 3};
```

Because the extra braces visually separate each row, however, it's a good idea to use them. In addition, the braces give you the ability to leave out initializers within a row without omitting the initializers for the rows that follow it. For instance, look at the following array definition:

```
int table[3][2] = {{1}, {3, 4}, {5}};
```

table[0][0] is initialized to 1, table[1][0] is initialized to 3, table[1][1] is initialized to 4, table[2][0] is initialized to 5. The uninitialized elements (in this case table[0][1] and table[2][1]) are automatically set to zero.

## Passing Two-Dimensional Arrays to Functions

Program 8-20 illustrates how to pass a two-dimensional array to a function. When a two-dimensional array is passed to a function, the parameter type must contain a size declarator for the number of columns. C++ needs this information to correctly translate a subscripted array reference, such as table[2][1], to the address in memory where that element is stored. Here is the header for the function showArray, from Program 8-20:

```
void showArray(const int array[][NUM_COLS], int numRows)
```

The showArray function can accept any two-dimensional integer array, as long as it has four columns. In Program 8-20, the contents of two separate arrays are displayed by this function.

## Program 8-20

```
// This program demonstrates how to pass
// a two-dimensional array to a function.
#include <iostream>
#include <iomanip>
using namespace std;

const int NUM_COLS = 4; // Number of columns in each array
const int TBL1_ROWS = 3; // Number of rows in table1
const int TBL2_ROWS = 4; // Number of rows in table2
void showArray(const int [][NUM_COLS], int); // Function prototype

int main()
{
   int table1[TBL1_ROWS][NUM_COLS] = { {1, 2, 3, 4},
                                       {5, 6, 7, 8},
                                       {9, 10, 11, 12} };
   int table2[TBL2_ROWS][NUM_COLS] = { { 10, 20, 30, 40},
                       { 50, 60, 70, 80},
                       { 90, 100, 110, 120},
                       {130, 140, 150, 160} };

   cout << "The contents of table1 are:\n";
   showArray(table1, TBL1_ROWS);
   cout << "\nThe contents of table2 are:\n";
   showArray(table2, TBL2_ROWS);

   return 0;
}

/**********************************************************************
 *                         showArray                                  *
 * This function displays the contents of a 2-D integer array.        *
 * Its first parameter receives the address of the array, which       *
 * has NUM_COLS columns. The second parameter receives the            *
 * number of rows in the array.                                       *
 **********************************************************************/
void showArray(int const array[][NUM_COLS], int numRows)
{
   for (int row = 0; row < numRows; row++)
   {
      for (int col = 0; col < NUM_COLS; col++)
         cout << setw(5) << array[row][col] << " ";
      cout << endl;
   }
}
```

**Program Output**
The contents of table1 are:
  1   2   3   4
  5   6   7   8
  9  10  11  12

The contents of table2 are:
 10  20  30  40
 50  60  70  80
 90 100 110 120
130 140 150 160

C++ requires the columns to be specified in the function prototype and header because of the way two-dimensional arrays are stored in memory. One row actually follows another, as shown in Figure 8-16.

## Figure 8-16

![](img/9245f44394d422ccff065269d9e9978e_576_0.png)

When the compiler generates code for accessing the elements of a two-dimensional array, it needs to know how many bytes separate the rows in memory. The number of columns is a critical factor in this calculation.

This required column information can also be provided with a typedef statement. Here is how a typedef declaration for a two-dimensional array might look:

```
typedef int intTable[][4];
```

This statement makes intTable an alias for a two-dimensional array with any number of rows and four columns. If this typedef statement had been included in Program 8-20, the prototype for the showArray function could then have been written as

```
void showArray(intTable, int);
```

and its function header could have been written as

```
void showArray(intTable array, int numRows)
```

## Summing All the Elements of a Two-Dimensional Array

In Program 8-19 we summed all the data in a two-dimensional array by using a nested loop and adding the contents of each array element to an accumulator. You will recall that the code to sum the array elements looked like this:

```
for (div = 0; div < NUM_DIVS; div++)
   for (qtr = 0; qtr < NUM_QTRS; qtr++)
      totalSales += sales[div][qtr];
}
```

NUM_DIVS was the number of rows in the array and NUM_QTRS was the number of columns. The outer loop iterates once for each row in the array and the inner loop iterates once for each column in the row.

## Summing the Rows of a Two-Dimensional Array

Sometimes, however, you need to calculate separately the sum of each row in a two-dimensional array. For example, suppose a two-dimensional array is used to hold a set of test scores for a group of students. Each row in the array is a set of scores for one student. To sum the scores for each student, you again use a pair of nested loops. The inner loop is used to add all the scores in a row, that is, all the scores for one student. The outer loop is executed once for each student. But now the accumulator must be set back to 0 for each row, before you begin accumulating its values. Also the sum of the row needs to be stored somewhere or displayed before beginning a new row. Here is an example.

```
const int NUM_STUDENTS = 3;   // Number of students
const int NUM_SCORES = 5;     // Number of test scores
double total;                 // Accumulator
double average;               // Holds a given student's average
double scores[NUM_STUDENTS][NUM_SCORES] = {{88, 97, 79, 86, 94},
                                               {86, 91, 78, 79, 84},
                                               {82, 73, 77, 82, 89}};

// Sum each student's test scores so his or her
// average can be calculated and displayed
for (int row = 0; row < NUM_STUDENTS; row++)
{
   // Reset accumulator to 0 for this student
   total = 0;

   // Sum a row
   for (int col = 0; col < NUM_SCORES; col++)
      total += scores[row][col];

   // Compute and display the average for this student
   average = total / NUM_SCORES;
   cout << "Score average for student "
      << (row + 1) << " is " << average << endl;
}
```

## Summing the Columns of a Two-Dimensional Array

Sometimes you may need to calculate the sum of each column in a two-dimensional array. Using the array of test scores from the previous example, suppose you wish to calculate the class average for each of the tests, rather than for each student. To do this, you must calculate the average of each column in the array. As in the previous example, this is accomplished with a set of nested loops. However, now the order of the two loops is reversed. The inner loop is used to add all the scores in a column, that is, all the scores for one test. The outer loop is executed once for each test. The following code illustrates this.

```
const int NUM_STUDENTS = 3; // Number of students
const int NUM_SCORES = 5; // Number of test scores
double total; // Accumulator
double average; // Holds average score on a given test
double scores[NUM_STUDENTS][NUM_SCORES] = {{88, 97, 79, 86, 94},
                                           {86, 91, 78, 79, 84},
                                           {82, 73, 77, 82, 89}};

// Calculate and display the class
// average for each test
for (int col = 0; col < NUM_SCORES; col++)
{
   // Reset accumulator to 0 for this test
   total = 0;

   // Sum a column
   for (int row = 0; row < NUM_STUDENTS; row++)
      total += scores[row][col];

   // Compute and display the class average for this test
   average = total / NUM_STUDENTS;
   cout << "Class average for test " << (col + 1)
      << " is " << average << endl;
}
