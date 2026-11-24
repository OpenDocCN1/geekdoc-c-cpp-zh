We can ask for the total number of elements and the number of elements of each dimension. We can get a pointer to the elements as they are laid out in memory as a matrix.

# We can subscript:

```
```
a(i,j);     // (i,j)th element (Fortran style), but range checked
a[i];       // ith row (C style), range checked
a[i][j];    // (i,j)th element (C style)
```
```

For a 2D Matrix, subscripting with [i] yields the 1D Matrix that is the 1st row. This means that we can extract rows and pass them to operations and functions that require a 1D Matrix or even a built-in array (a[i].data()). Note that a(i,j) may be faster than a[i][j], though that will depend a lot on the compiler and optimizer.

![](bbox=[0.2, 0.37, 0.76, 0.45])

# We can take slices:

```
```
a.slice(i);     // the rows from the a[i] to the last
a.slice(i,n);   // the rows from the a[i] to the a[i+n-1]
```
```

![](bbox=[0.17, 0.56, 0.76, 0.69])

Note that a slice of a 2D Matrix is itself a 2D Matrix (possibly with fewer rows).

The distributed operations are the same as for 1D Matrixes. These operations don't care how we organize the elements; they just apply to all elements in the order those elements are laid down in memory:

```
```
Matrix<int,2> a2 = a; // copy initialization
a = a2;               // copy assignment
a *= 7;               // scaling (and +=, -=, /=, etc.)
a.apply(f);           // a[i][j]=f(a[i][j]) for each element a[i][j]
a.apply(f,7);         // a[i][j]=f(a[i][j],7) for each element a[i][j]
b=apply(f,a);         // make a new Matrix with b[i][j]=f(a[i][j])
b=apply(f,a,7);       // make a new Matrix with b[i][j]=f(a[i][j],7)
```
```