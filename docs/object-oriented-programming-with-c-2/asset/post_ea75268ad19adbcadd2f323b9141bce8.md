
column and so on. Let us now proceed to understand the flexibility provided by two-dimensional arrays in processing tables of values.

## Program 8.10 To Find the Sum of Each Row and Each Column of a Matrix

```cpp
#include <iostream.h>
#include <iomanip.h>
int main(void)
{
int a[10][10], i, j, s[10], m, n;
cout << "Enter no. of rows 1-10 \n";
cin >> m;
cout << "Enter no. of columns 1-10 \n";
cin >> n;
cout << "Enter the elements of matrix a \n";
for (i = 0; i < m; i++)
for (j = 0; j < n; j++)
cin >> a[i][j];
cout << " Matrix a \n";
for (i = 0; i < m; i++)
{
for (j = 0; j < n; j++)
cout << setw(4) << a[i][j];
cout << "\n";
}
// Finding sum of each row begins
for (i = 0; i < m; i++)
{
s[i] = 0;
for (j = 0; j < n; j++)
s[i] += a[i][j];
cout << " sum of values in row number " << i << " = " << s[i]
<< "\n";
}
// finding sum of each row ends
// Finding sum of each column begins
for (i = 0; i < n; i++)
{
s[i] = 0;
for (j = 0; j < m; j++)
s[i] += a[j][i];
cout << " sum of values in column number " << i << " = " << s[i]
<< "\n";
}
// finding sum of each column ends
return 0;
}
```

### Input-Output

Enter no. of rows 1-10
3
Enter no. of columns 1-10
3
Enter the elements of matrix a
1 2 3 4 5 6 7 8 9
Matrix a
1 2 3
4 5 6
7 8 9
sum of values in row number 0 = 6
sum of values in row number 1 = 15
sum of values in row number 2 = 24
sum of values in column number 0 = 12
sum of values in column number 1 = 15
sum of values in column number 2 = 18

### Explanation

In Program 8.10, a is an array of size 10 and 10. m and n are to collect no. of rows and no. of columns respectively, which lie within 1 and 10. First, the m * n elements of the matrix are accepted into the array a. The array elements are displayed in matrix form. To find the sum of each row and column, we use a 1-d array namely s of size 10, s[0] is made to collect the sum of the first row or column, s[1] is made to collect the sum of the second row or column and so on.

The following segment is responsible for finding the sum of each row:

```cpp
for ( i = 0; i < m; i++)
{
s[i] = 0;
for ( j = 0; j < n; j++)
s[i] += a[i][j];
cout << " sum of values in row number" << i << "=" << s[i]
<< "\n";
}
```

Note that the outer loop is to select each row of the matrix a. When i = 0, the first row is selected. After the execution of the statements in the body of the loop, s[0] collects the sum of the first row and it is displayed. When i becomes 1, s[1] collects the sum of the elements in the second row and it is displayed so on.

Similarly, the sum of the elements in each column are also found out and displayed with the program segment:

```cpp
for ( i = 0; i < n; i++)
{
s[i] = 0;
for( j = 0; j < m; j++)
    s[i] += a[j][i];
cout << " sum of values in column number" << i << "=" << s[i]
    << "\n";
}
```

Note that this time the outer loop selects each column in the matrix.

### To find the sum of two matrices:

If a and b represent two matrices with the order m1*n1 and m2*n2 respectively, they are said to be compatible for addition, if both of them are of the same order. That is, the no. of rows of a is same as that of b(m1 = m2) and the no. of columns of a is same as that of b(n1 = n2). Addition operation over a and b produces another matrix c, which is also the same order as a and b. The element in ith row and jth column of c is obtained by summing the elements in ith row and jth column of a and b.

### EXAMPLE

| 2 | 3 | 4 |
|---|---|---|
| 1 | 2 | 6 |
| 5 | 7 | 8 |

| 1 | 4 | 7 |
|---|---|---|
| 2 | 5 | 9 |
| 2 | 4 | 7 |

| 2+1 | 3+4 | 4+7 |
|---|---|---|
| 1+2 | 2+5 | 6+9 |
| 5+2 | 7+4 | 8+7 |

a + b =

| 3 | 7 | 11 |
|---|---|---|
| 3 | 7 | 15 |
| 7 | 11 | 15 |

## Program 8.11 To Add Two Matrices

```cpp
#include <iostream.h>
#include <process.h>
#include <iomanip.h>

int main(void)
{
   int a[10][10], b[10][10], s[10][10], m1, n1, m2, n2, i, j;

   cout << "Enter no. of rows and columns of matrix a \n";
   cin >> m1 >> n1;
   cout << "Enter no. of rows and no. of columns of matrix b \n";
   cin >> m2 >> n2;
   if ( ( m1 != m2 ) || ( n1 != n2 ) )
   {
       cout << "Matrices not compatible for addition \n";
       exit(1);
   }

   cout << "Enter the elements of a \n";
   for ( i = 0; i < m1; i++)
   for ( j = 0; j < n1; j++)
   cin >> a[i][j];

   cout << "Enter the elements of b \n";
   for ( i = 0; i < m2; i++)
   for ( j = 0; j < n2; j++)
   cin >> b[i][j];

   // Summation begins
   for ( i = 0; i < m1; i++)
   for ( j = 0; j < n1; j++)
   s[i][j] = a[i][j] + b[i][j];

   // Summation ends
   cout << "Matrix a \n";
   for ( i = 0; i < m1; i++)
   {
       for ( j = 0; j < n1; j++)
       cout << setw(4) << a[i][j];
       cout << "\n";
   }

   cout << "\n\n";
   cout << "Matrix b \n";
   for ( i = 0; i < m1; i++)
   {
       for ( j = 0; j < n1; j++)
       cout << setw(4) << b[i][j];
       cout << "\n";
   }

   cout << "\n\n";
   cout << "Sum Matrix \n";
   for ( i = 0; i < m1; i++)
   {
       for ( j = 0; j < n1; j++)
       cout << setw(4) << s[i][j];
       cout << "\n";
   }
   return 0;
}
```

### Input-Output:

Enter no. of rows and columns of matrix a
2 3
Enter no. of rows and no. of columns of matrix b
2 3
Enter the elements of a
1 2 3 4 5 6
Enter the elements of b
6 5 4 3 2 1
Matrix a
1 2 3
4 5 6
Matrix b
6 5 4
3 2 1
Sum Matrix
7 7 7
7 7 7

### Explanation

In Program 8.11, a, b and s are declared to be arrays of two dimensions of int type and size 10 * 10. a and b represent the two input matrices, which are to be added. s represents the resultant sum matrix. Variables m1 and n1 are to collect the no. of rows and columns of a. Variables m2 and n2 are to collect the no. of rows and columns of b. We know that, for a and b to be added, both a and b should be of the same order. That is, m1 = m2 and n1 = n2. This compatibility for addition is first checked. If a and b are not compatible, the program exits reporting the appropriate error. This is accomplished by the following segment :

```cpp
if ( ( m1 != m2 ) || ( n1 != n2 ) )
{
    cout << "Matrices not compatible for addition \n";
    exit(1);
}
```

After the matrices are found to be compatible for addition, summation begins. The segment responsible for summation is :

```cpp
/* Summation begins */
    for( i = 0; i < m1; i++)
    for( j = 0; j < n1; j++)
    s[i][j] = a[i][j] + b[i][j];
/* Summation ends */
```

After finding the sum matrix, all the three matrices are displayed.

### To find the product of two matrices:

Suppose a and b represent two matrices of order m1*n1 and m2*n2 respectively. They are said to be compatible for multiplication, if the no. of columns of a is same as the no. of rows of b. That is, n1 = m2. Multiplication operation over a and b produces another matrix c, which is of the order m1*n2. The element in ith row and jth column of c is obtained by summing the products of the pairs of elements in the corresponding positions of ith row of a and jth column of b.

### EXAMPLE

| 1 | 4 |
|---|---|
| 2 | 5 |

| 4 | 7 |
|---|---|
| 5 | 9 |

| 1*4+4*5 | 1*7+4*9 |
|---|---|
| 2*4+5*5 | 2*7+5*9 |

a * b =

| 24 | 43 |
|---|---|
| 33 | 59 |

## Program 8.12 To Multiply Two Matrices

```cpp
#include <iostream.h>
#include <process.h>
#include <iomanip.h>
int main(void)
{
 int a[10][10], b[10][10], p[10][10], m1, n1, m2, n2, i, j, k;
 cout << "Enter no. of rows and columns of matrix a \n";
 cin >> m1 >> n1;
 cout << "Enter no. of rows and columns of b \n";
 cin >> m2 >> n2;
 if ( n1 != m2 )
 {
 cout << "Matrices are not compatible \n";
 exit(1);
 }
 cout << "Enter the elements of a \n";
 for ( i = 0; i < m1; i++)
 for ( j = 0; j < n1; j++)
 cin >> a[i][j];
 cout << "Enter the elements of b \n";
 for ( i = 0; i < m2; i++)
   for ( j = 0; j < n2; j++)
      cin >> b[i][j];

 /* Multiplication of matrices a & b begins */
 for ( i = 0; i < m1; i++)
   for ( j = 0; j < n2; j++)
   {
      p[i][j] = 0;
      for ( k = 0; k < n1; k++)
         p[i][j] += a[i][k] * b[k][j];
   }

 /* Multiplication of matrices of a & b ends */

 cout << "Matrix a \n";
 for ( i = 0; i < m1; i++)
 {
   for ( j = 0; j < n1; j++)
      cout << setw(4) << a[i][j];
   cout << "\n";
 }
 cout << "Matrix b \n";
 for ( i = 0; i < m2; i++)
 {
   for ( j = 0; j < n2; j++)
      cout << setw(4) << b[i][j];
   cout << "\n";
 }
 cout << "Matrix p \n";
 for ( i = 0; i < m1; i++)
 {
   for ( j = 0; j < n2; j++)
      cout << setw(4) << p[i][j];
   cout << "\n";
 }

 return 0;
}
```

### Input-Output:

Enter no. of rows and columns of matrix a
2 3
Enter no. of rows and columns of b
3 2
Enter the elements of a
