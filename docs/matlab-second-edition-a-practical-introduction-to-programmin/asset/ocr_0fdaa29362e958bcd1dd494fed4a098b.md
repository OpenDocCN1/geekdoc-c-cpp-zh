The first step is to augment the coefficient matrix A with b to get an augmented matrix [A|b]:

```
[1 2 2]
[2 2 6]
```

For forward elimination, we want to get a 0 in the a21 position. To accomplish this, we can modify the second line in the matrix by subtracting from it 2 * the first row.

The way we would write this ERO follows:

```
[1 2 2]   [1  2  2]
[2 2 6] R2 -> 2R1 -> R2 [0 -2  2]
```

Now, putting it back in matrix equation form:

```
[1  2] [x1]   [2]
[0 -2] [x2] = [2]
```

says that the second equation is now -2x2 = 2, so x2 = -1. Plugging into the first equation,

```
x1 + 2(-1) = 2, so x1 = 4
```

This is back substitution.

# Gauss-Jordan elimination

The Gauss-Jordan elimination method starts the same way that the Gauss elimination method does, but then instead of back substitution, the elimination continues. The Gauss-Jordan method consists of:

+   - Creating the augmented matrix [A|b]
+   - Forward elimination by applying EROs to get an upper triangular form
+   - Back elimination to a diagonal form that yields the solution

For a 2 x 2 system, this method would yield

```
[a11 a12 b1]   [a'11 0 b'1]
[a21 a22 b2] -> [0  a'22 b'2]
```

and for a 3 x 3 system,

```
[a11 a12 a13 b1]   [a'11 0  0  b'1]
[a21 a22 a23 b2] -> [0  a'22 0  b'2]
[a31 a32 a33 b3]   [0  0   a'33 b'3]
```

Note that the resulting diagonal form does not include the right-most column.

For example, for the 2 x 2 system, forward elimination yielded the matrix:

```
[1 2 2]
[0 -2 2]
```