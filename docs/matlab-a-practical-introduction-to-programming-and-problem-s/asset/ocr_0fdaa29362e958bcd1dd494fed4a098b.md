The first step is to augment the coefficient matrix A with b to get an augmented matrix [A|b]:

![](bbox=[0.36, 0.16, 0.44, 0.2])

For forward elimination, we want to get a 0 in the \(a_{21}\) position. To accomplish this, we can modify the second line in the matrix by subtracting from it 2 * the first row.

The way we would write this ERO follows:

![](bbox=[0.26, 0.3, 0.54, 0.35])

Now, putting it back in matrix equation form:

![](bbox=[0.31, 0.38, 0.54, 0.43])

says that the second equation is now \(-2x_2 = 2\), so \(x_2 = -1\). Plugging into the first equation,

\(x_1 + 2(-1) = 2\), so \(x_1 = 4\)

This is back substitution.

# Gauss-Jordan elimination

The Gauss-Jordan elimination method starts the same way that the Gauss elimination method does, but then instead of back substitution, the elimination continues. The Gauss-Jordan method consists of:

+   - Creating the augmented matrix [A|b]
+   - Forward elimination by applying EROs to get an upper triangular form
+   - Back elimination to a diagonal form that yields the solution

For a \(2 \times 2\) system, this method would yield

![](bbox=[0.26, 0.72, 0.54, 0.77])

and for a \(3 \times 3\) system,

![](bbox=[0.21, 0.79, 0.59, 0.85])

Note that the resulting diagonal form does not include the right-most column. For example, for the \(2 \times 2\) system, forward elimination yielded the matrix:

![](bbox=[0.36, 0.89, 0.44, 0.94])