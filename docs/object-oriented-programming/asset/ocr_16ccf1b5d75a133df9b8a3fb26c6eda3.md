# Q4. Write a program to perform addition, subtraction, multiplication, and transpose of a matrix.

Ans. A C++ program performing transpose of a matrix is as follows:

```
#include <iostream.h>
#include <string.h>
#include <stdio.h>
#include <conio.h>
#include <iomanip.h>
class Matrix
{
public:
int rows,cols;
int matrix[5][5];
Matrix()
{
cout<<"\n Enter the data for matrix";
cout<<"\n Enter the number of rows";
cin>>rows;
cout<<"\n Enter the number of columns";
cin>>cols;
}
void createMatrix();
};
void Matrix::createMatrix()
{
int i,j;
for(i=0;i<rows;i++)
for(j=0;j<cols;j++)
{
cout<<"Enter the element of matrix["<<i<<"]["<<j<<"] :";
cin>>matrix[i][j];
}
}
void addMatrix(Matrix m1, Matrix m2)
{
int add[5][5];
int i,j,r1,c1,r2,c2;
r1=m1.rows;
c1=m1.cols;
r2=m2.rows;
c2=m2.cols;
for(i=0;i<r1;i++)
{
for(j=0;j<c1;j++)
{
add[i][j] = m1.matrix[i][j] + m2.matrix[i][j];
}
}
cout<<"Addition of two arrays is as follows \n";
for(i=0;i<r1;i++)
```