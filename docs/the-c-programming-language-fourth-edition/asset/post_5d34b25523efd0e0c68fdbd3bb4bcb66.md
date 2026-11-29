
## 29.5 Solving Linear Equations

The code for a numerical computation makes sense if you understand the problem being solved and the math used to express the solution and tends to appear to be utter nonsense if you don’t. The example used here should be rather trivial if you have learned basic linear algebra; if not, just see it as an example of transcribing a textbook solution into code with minimal rewording.

The example here is chosen to demonstrate a reasonably realistic and important use of matrices.

We will solve a set (any set) of linear equations of this form:

\[
\begin{aligned}
a_{1,1}x_1 + \cdots + a_{1,n}x_n &= b_1,\\
&\vdots\\
a_{n,1}x_1 + \cdots + a_{n,n}x_n &= b_n.
\end{aligned}
\]

Here, the $x$s designate the $\mathbf{n}$ unknowns; $a$s and $b$s are given constants. For simplicity, we assume that the unknowns and the constants are floating-point values. The goal is to find values for the unknowns that simultaneously satisfy the $\mathbf{n}$ equations. These equations can compactly be expressed in terms of a matrix and two vectors:

\[
\mathbf{Ax} = \mathbf{b}
\]

Here, $\mathbf{A}$ is the square $\mathbf{n}$-by-$\mathbf{n}$ matrix defined by the coefficients:

\[
\mathbf{A} =
\begin{bmatrix}
a_{1,1} & \cdots & a_{1,n}\\
\vdots & \ddots & \vdots\\
a_{n,1} & \cdots & a_{n,n}
\end{bmatrix}
\]

The vectors $\mathbf{x}$ and $\mathbf{b}$ are the vectors of unknowns and constants, respectively:

\[
\mathbf{x} =
\begin{bmatrix}
x_1\\
\vdots\\
x_n
\end{bmatrix},
\quad
\mathbf{b} =
\begin{bmatrix}
b_1\\
\vdots\\
b_n
\end{bmatrix}
\]

This system may have zero, one, or an infinite number of solutions, depending on the coefficients of the matrix A and the vector b. There are various methods for solving linear systems. We use a classic scheme, called Gaussian elimination [Freeman,1992], [Stewart,1998], [Wood,1999]. First, we transform A and b so that A is an upper-triangular matrix. By “upper-triangular,” we mean all the coefficients below the diagonal of A are zero. In other words, the system looks like this:

\[
\begin{bmatrix}
a_{1,1} & \cdots & a_{1,n}\\
 & \ddots & \vdots\\
0 & \cdots & a_{n,n}
\end{bmatrix}
\begin{bmatrix}
x_1\\
\vdots\\
x_n
\end{bmatrix}
=
\begin{bmatrix}
b_1\\
\vdots\\
b_n
\end{bmatrix}
\]

This is easily done. A zero for position a(i,i) is obtained by multiplying the equation for row i by a constant so that a(i,j) equals another element in column j, say a(k,j). That done, we just subtract the two equations, and a(i,j) = 0 and the other values in row i change appropriately.

If we can get all the diagonal coefficients to be nonzero, then the system has a unique solution, which can be found by “back substitution.” The last equation is easily solved: $a_{n,n}x_n = b_n$.

Obviously, x[n] is b[n]/a(n,n). That done, eliminate row n from the system and proceed to find the value of x[n−1], and so on, until the value for x[1] is computed. For each n, we divide by a(n,n) so the diagonal values must be nonzero. If that does not hold, the back substitution method fails, meaning that the system has zero or an infinite number of solutions.

### 29.5.1 Classical Gaussian Elimination

Now let us look at the C++ code to express this. First, we’ll simplify our notation by conventionally naming the two **Matrix** types that we are going to use:

![](img/d35e316d9d264e58e4b30297cdbb6059_1892_0.png)

```cpp
using Mat2d = Matrix<double,2>;
using Vec = Matrix<double,1>;
```

Next, we will express our desired computation:

```cpp
Vec classical_gaussian_elimination(Mat2d A, Vec b)
{
    classical_elimination(A, b);
    return back_substitution(A, b);
}
```

That is, we make copies of our inputs **A** and **b** (using call-by-value), call a function to solve the system, and then calculate the result to return by back substitution. The point is that our breakdown of the problem and our notation for the solution are right out of the textbook. To complete our solution, we have to implement **classical_elimination()** and **back_substitution()**. Again, the solution is in the textbook:

```cpp
void classical_elimination(Mat2d& A, Vec& b)
{
    const size_t n = A.dim1();
    // traverse from 1st column to the next-to-last, filling zeros into all elements under the diagonal:
    for (size_t j = 0; j != n-1; ++j) {
        const double pivot = A(j, j);
        if (pivot == 0) throw Elim_failure(j);
        // fill zeros into each element under the diagonal of the ith row:
        for (size_t i = j+1; i != n; ++i) {
            const double mult = A(i,j) / pivot;
            A[i][slice(j)] = scale_and_add(A[i][slice(j)], -mult, A[j][slice(j)]);
            b(i) -= mult*b(j); // make the corresponding change to b
        }
    }
}
```

The pivot is the element that lies on the diagonal of the row we are currently dealing with. It must be nonzero because we need to divide by it; if it is zero, we give up by throwing an exception:

```cpp
Vec back_substitution(const Mat2d& A, const Vec& b)
{
    const size_t n = A.dim1();
    Vec x(n);
    for (size_t i = n-1; i >= 0; --i) {
        double s = b(i) - dot_product(A[i][slice(i+1)], x(slice(i+1)));
        if (double m = A(i,i))
            x(i) = s/m;
        else
            throw Back_subst_failure(i);
    }
    return x;
}
```

### 29.5.2 Pivoting

We can avoid the divide-by-zero problem and also achieve a more robust solution by sorting the rows to get zeros and small values away from the diagonal. By “more robust” we mean less sensitive to rounding errors. However, the values change as we go along placing zeros under the diagonal, so we have to also reorder to get small values away from the diagonal (that is, we can’t just reorder the matrix and then use the classical algorithm):

```cpp
void elim_with_partial_pivot(Mat2d& A, Vec& b)
{
    const size_t n = A.dim1();
    for (size_t j = 0; j != n; ++j) {
        size_t pivot_row = j;
        // look for a suitable pivot:
        for (size_t k = j+1; k != n; ++k)
            if (abs(A(k,j)) > abs(A(pivot_row,j)))
                pivot_row = k;
        // swap the rows if we found a better pivot:
        if (pivot_row != j) {
            A.swap_rows(j,pivot_row);
            std::swap(b(j),b(pivot_row));
        }
        // elimination:
        for (size_t i = j+1; i != n; ++i) {
            const double pivot = A(j,j);
            if (pivot == 0) error("can't solve: pivot==0");
            const double mult = A(i,j)/pivot;
            A[i].slice(j) = scale_and_add(A[i].slice(j), -mult, A[j].slice(j));
            b(i) -= mult*b(j);
        }
    }
}
```

We use **swap_rows()** and **scale_and_add()** to make the code more conventional and to save us from writing an explicit loop.

### 29.5.3 Testing

Obviously, we have to test our code. Fortunately, there is a simple way to do that:

```cpp
void solve_random_system(size_t n)
{
    Mat2d A = random_matrix(n); // generate random Mat2d
    Vec b = random_vector(n); // generate random Vec
    cout << "A = " << A << endl;
    cout << "b = " << b << endl;
    try {
        Vec x = classical_gaussian_elimination(A, b);
        cout << "classical elim solution is x = " << x << endl;
        Vec v = A * x;
        cout << " A * x = " << v << endl;
    }
    catch(const exception& e) {
        cerr << e.what() << endl;
    }
}
```

We can get to the catch-clause in three ways:

- A bug in the code (but, being optimists, we don’t think there are any)
- An input that trips up classical_elimination() (using elim_with_partial_pivot() would minimize the chances of that)
- Rounding errors

However, our test is not as realistic as we’d like because genuinely random matrices are unlikely to cause problems for classical_elimination().

To verify our solution, we print out A*x, which had better equal b (or close enough for our purpose, given rounding errors). The likelihood of rounding errors is the reason we didn’t just do: if (A*x!=b) error("substitution failed");

Because floating-point numbers are just approximations to real numbers, we have to accept approximately correct answers. In general, using == and != on the result of a floating-point computation is best avoided: floating-point is inherently an approximation. Had I felt the need for a machine check, I would have defined an equal() function with a notion of which error ranges to consider acceptable and then written:

```cpp
if (equal(A*x,b)) error("substitution failed");
```
