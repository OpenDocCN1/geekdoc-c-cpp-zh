often used in computer graphics programs. If we consider the vector as a one-dimensional array with m rows, it can be multiplied by a matrix with n rows and m columns. The resulting product vector will be a vector with n rows. Multiplying the n x m matrix aMatrix times the vector aVector with m rows yields a product vector called bVector with each of its n entries defined as:

\( bVector[i] = \sum_{j=1}^{m} aMatrix[i][j] \times aVector[j] \)

In our example of Chap27_Multiply a 4x4 matrix is multiplied times a 4x1 vector. With a click on Multiply.sln, you can bring it into Visual C++. Build it and execute it to see its operation. The matrix-vector multiplication that it performs is often used in three-dimensional graphics operations including the rotation and translation of objects.

The file Multiply.cpp is shown in Table 2.7. The matrix multiplying function MatrixMult is declared in line 04 with three double precision floating point pointers as arguments. In main(), from lines 08–10,

```
Table 2.7 Listing of Multiply.cpp

01 /*A Matrix Multiplication Example Using Pointers*/
02 #include <stdio.h>
03 #include <conio.h>
04 void MatrixMult(double*, double*, double*);
05 void main(void)
06 {
07   int i,j;
08   double aMatrix[4][4];
09   double aVector[4];
10   double bVector[4];
11   printf("\nThe initial set of values in aMatrix \n");
12   for (i=0;i<4;i++)
13   for(j=0;j<4;j++)
14   {
15   aMatrix[i][j]=1. + double(i);
16   printf("%8.2f ",aMatrix[i][j]);
17   }
18   printf("\n");
19 }
20 printf("\nThese are the values for aVector");
```