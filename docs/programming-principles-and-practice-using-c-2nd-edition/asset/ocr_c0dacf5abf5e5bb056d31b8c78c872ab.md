```
a.dim30();          // number of elements in dimension 3
int* p = a.data();  // extract data as a pointer to a C-style array
a(i,j,k);           // i(j,j,kth element (fortran style), but range checked
a[i];               // i'th row (C style), range checked
a[i][j][k];         // i (i,j,kth element (C style)
a.slice(i);         // the rows from the ith to the last
a.slice(j,j);       // the rows from the jth to the jth
Matrix<int,3> a2 = a; // copy initialization
a = a2;             // copy assignment
a ^= 7;             // scaling (and +=, -=, /=, etc.)
a.apply(f);         // a[i,j,k]=f(a[i,j,k]) for each element a[i,j,k]
a.apply(f,7);       // a[i,j,k]=f(a[i,j,k],7) for each element a[i,j,k]
b=apply(f,a);       // make a new Matrix with b[i,j,k]=f(a[i,j,k])
b=apply(f,a,7);     // make a new Matrix with b[i,j,k]=f(a[i,j,k],7)
a.swap_rows(7,9);   // swap rows a[7] <-> a[9]
```

If you understand 2D Matrices, you understand 3D Matrices. For example, here a is 3D, so a[i] is 2D (provided i is in range), a[i][j] is 1D (provided j is in range), and a[i][j][k] is the int element (provided k is in range).
We tend to see the world as three-dimensional. That leads to obvious uses of 3D Matrices in modeling (e.g., a physics simulation using a Cartesian grid):

```
int grid_nx;        // grid resolution; set at startup
int grid_ny;
int grid_nz;
Matrix<double,3> cube(grid_nx, grid_ny, grid_nz);
```

And then if we add time as a fourth dimension, we get a 4D space needing a 4D Matrix. And so on.
For a more advanced version of Matrix, supporting general N-dimensional matrices, see Chapter 29 of The C++ Programming Language.

# 24.6 An example: solving linear equations

The code for a numerical computation makes sense if you understand the math that it expresses and tends to appear to be utter nonsense if you don't. The example used here should be rather trivial if you have learned basic linear algebra; if not, just see it as an example of transcribing a textbook solution into code with minimal rewording.

The example here is chosen to demonstrate a reasonably realistic and important use of Matrices. We will solve a set (any set) of linear equations of this form: