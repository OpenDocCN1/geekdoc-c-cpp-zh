
1 2 3 4 5 6
Enter the elements of b
1 2 3 4 5 6
Matrix a
1 2 3
4 5 6
Matrix b
1 2
3 4
5 6
Matrix p
22 28
49 64

## Explanation

In Program 8.12, a, b and p are declared to be arrays of two dimensions of type int and size 10 * 10. a and b represent two input matrices, which are to be multiplied. P represents the resultant product matrix. Variables m1 and n1 are to collect the no. of rows and columns of a. Variables m2 and n2 are to collect the no. of rows and columns of b. The no. of rows and columns values for both a and b are expected to lie in between 1 and 10. Before proceeding to multiply a and b, we first find whether the matrices are compatible for multiplication. If they are not, the program exits reporting the appropriate error. The following segment does this:

```
if ( n1 != m2 )
{
    cout << "Matrices are not compatible \n";
    exit(1);
}
```

After the matrices a and b are found to be compatible for multiplication, multiplication proceeds, which is accomplished by the following segment:

```
/* Multiplication of matrices a & b begins */
for ( i = 0; i < m1; i++)
    for ( j = 0; j < n2; j++)
    {
        p[i][j] = 0;
        for( k = 0; k < n1; k++)
            p[i][j] += a[i][k] * b[k][j];
    }
```

```
/* Multiplication of matrices of a & b ends */
```

After multiplication, all the three matrices a, b and p are displayed.

## 8.4.2 Three-dimensional Arrays

An array with three subscripts is termed as three-dimensional array. A three-dimensional array is a collection of one or more two-dimensional arrays, all of which share a common name and are distinguishable by values of the first subscript of the three-dimensional array. A three-dimensional array is thus an array of two-dimensional arrays. We know that a two-dimensional array is used to store a table of values. So, a three-dimensional array enables us to form a group of tables and perform collective manipulations over them in a fairly easier manner.

### Declaration of three-dimensional arrays: Syntax of declaration of a 3-d array is as follows:

```
data-type variable-name[size1][size2][size3];
```

data-type refers to any data type supported by C++. variable-name refers to the array name. size1 indicates the no. of tables being grouped together. size2 indicates the no. of rows of each table. size3 indicates the no. of columns of each table.

Each element in a 3-d array is identified by the array name followed by a pair of square brackets enclosing a table-number, followed by a pair of square brackets enclosing a row-number, followed by a pair of square brackets enclosing a column-number. Table-number ranges from 0 to size1 minus 1. When table-number is 0, first table is selected. When table-number is 1, second table is selected and so on. Row-number ranges from 0 to size2 minus 1. When row-number is 0, first row is selected. When row-number is 1, second row is selected and so on. Column-number ranges from 0 to size3 minus 1. When column-number is 0, first column is selected. When column-number is 1, second column is selected and so on.

### EXAMPLE

```
int a[2][4][5];
```

a is declared to be a 3-d array. It can accommodate two tables of values, each table having four rows and five columns. Each element in the array is identified by the array name a, followed by a pair of square brackets enclosing a table-number, followed by a pair of square brackets enclosing a row-number, followed by another pair of square brackets enclosing a column-number. Table-number for a ranges from 0 to 1. Row-number ranges from 0 to 3 and column-number ranges from 0 to 4.

- a[0][0][0] indicates data item in first table, first row, first column.
- a[1][0][0] indicates data item in second table, first row, first column.
- a[1][1][2] indicates data item in second table, second row, third column.

Note: A three-dimensional array is used to store logically related group of tables. Values. Three loops (Preferably, for loops) are used to access each element in the tables. First loop is to select each table. Second loop is to select each row of the selected table. Third loop is used to access each value in the row and table selected.

### Program 8.13 To Accept the Elements of a 3-d Array and Display Them

```
#include <iostream.h>
#include <conio.h>
int main(void)
{
int a[2][2][2], i, j, k;
cout << "Enter the elements of a of order 2*2*2 \n";
for ( i = 0; i < 2; i++)
{
    for (j = 0; j < 2; j++)
    for (k = 0; k < 2; k++)
    cin >> a[i][j][k];
}
cout << "\n The 3-d array a \n\n";
for ( i = 0; i < 2; i++)
{
    cout << "a-Table" << i+1 << " \n\n";
    for ( j = 0; j < 2; j++)
    {
        for ( k = 0; k < 2; k++)
        cout << setw(4) << a[i][j][k];
        cout << "\n";
    }
    cout << "\n\n";
}
return 0;
```

### Input-Output:

Enter the elements of a of order 2*2*2
1 2 3 4 5 6 7 8
The 3-d array a
a-Table1
1 2
3 4
a-Table2
5 6
7 8

### Explanation

In Program 8.13, a has been declared to be a 3-d array of size 2*2*2. The array a can thus accommodate two tables, each with two rows and two columns. The outer most loop (i loop) is to select each table. j loop is used to select each row of the table selected by i. The inner most loop (k loop) is used to select the elements of the row selected by j.

When i = 0 ( First table),
j = 0 (First row in first table),
k ranges from 0 to 1 to select all the elements in the first row of the first table.
j = 1 ( Second row in first table),
k ranges from 0 to 1 to select all the elements in the second row of the first table.
All the elements of the first table have now been accessed.

When i = 1 (second table),
j = 0 (First row in the second table),
k ranges from 0 to 1 to select all the elements in the first row of the second table.
j = 1 ( Second row in the second table),
k ranges from 0 to 1 to select all the elements in the second row of the second table.
All the elements of the second table have now been accessed.

On the similar lines, we can think of arrays of four dimensions, arrays of five dimensions and so on (An array of n-dimension can be thought of as a group of one or more logically related arrays of dimension n-1). The limit on the dimensionality is dependent on the C++ compiler being used and availability of memory.

Initialization of three-dimensional arrays: Even the three-dimensional arrays can also be initialized. The following program illustrates this. The initializers' list can have a list of values separated by commas in its simplest form. It can specify the values for each table of the array separately by enclosing them within inner pairs of braces. In Program 8.14, we demonstrate these. It is left as an exercise to the readers to test the other variations on the lines of the variations of two-dimensional arrays initialization.

### Program 8.14 To Illustrate Initialization of 3-d Arrays

```
#include <iostream.h>
#include <iomanip.h>
int main( void )
{
   int a[2][2][2] = { 1, 2, 3, 4, 5, 6, 7, 8};
   int b[2][2][2] = { { {1, 2}, {3, 4}},
                      {{5, 6}, {7, 8}}};
   int i, j, k;
   cout << "Array a\n";
   for( i = 0; i < 2; i++)
   {
      for( j = 0; j < 2; j++)
      {
         for( k = 0; k < 2; k++)
            cout << setw(4) << a[i][j][k];
         cout << "\n";
      }
      cout << "\n";
   }
   cout << "Array b\n";
for (i = 0; i < 2; i++)
{
    for (j = 0; j < 2 ; j++)
    {
        for (k = 0; k < 2; k++)
        {
            cout << setw(4) << b[i][j][k];
            cout << "\n";
        }
        cout << "\n";
    }
}
return 0;
}
```

### Input-Output:

Array a
1 2
3 4
5 6
7 8
Array b
1 2
3 4
5 6
7 8

## 8.5 Arrays and Functions

We now know that arrays facilitate collective manipulations over a group of similar data items in a fairly easier way. The collective manipulations may be displaying the elements in an array, summing up the elements in an array, finding the largest element in an array or sorting the elements in an array in some order. So far, the collective manipulations have been accomplished through the statements in main() only. If collective manipulation, say, displaying a list of numbers, has to be repeated for more than one array then, we would be finally inclined to think of defining a function for the purpose with an array itself as its argument. C++ does permit passing arrays as arguments to functions. Once an array is passed as an argument to a function, all the elements of the array can be operated upon by the statements of the function.

### 8.5.1 One-dimensional Arrays as Arguments to Functions

To make a function take an array of one dimension as its input to be provided by a calling program, we need to define the function with two formal parameters: (a) Array name with data type specified and (b) the no. of elements of the array being passed, while defining the function as:

```
{
 data-type function-name (data-type array_name[], int size)
}
```
