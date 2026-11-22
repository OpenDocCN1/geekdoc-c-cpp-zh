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

# Explanation

In Program 8.12, a, b and p are declared to be arrays of two dimensions of type int and size 10 * 10. a and b represent two input matrices, which are to be multiplied. P represents the resultant product matrix. Variables n1 and n1 are to collect the no. of rows and columns of a. Variables m2 and n2 are to collect the no. of rows and columns of b. The no. of rows and columns values for both a and b are expected to lie in between 1 and 10. Before proceeding to multiply a and b, we first find whether the matrices are compatible for multiplication. If they are not, the program exits reporting the appropriate error. The following segment does this:

```
if ( n1 != m2 )
{
    cout << "Matrices are not compatible \\n";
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