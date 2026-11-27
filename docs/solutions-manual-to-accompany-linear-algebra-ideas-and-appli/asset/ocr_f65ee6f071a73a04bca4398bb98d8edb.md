# EXAMPLE 2.17

Determine whether or not the following vectors are linearly independent:

```
[ 3 ]   [ -2 ]   [ 4 ]
[ 1 ]   [  2 ]   [ 3 ]
[ -2]   [  0 ]   [ 5 ]
[ 4 ]   [  3 ]   [ 2 ]
```

Solution. These vectors are the columns of

```
A = [ 3  -2   4 ]
    [ 1   2   3 ]
    [ -2  0   5 ]
    [ 4   3   2 ]
```

The row reduced echelon form of A is

```
[ 1  0  0 ]
[ 0  1  0 ]
[ 0  0  1 ]
[ 0  0  0 ]
```

showing that A has rank 3. Hence, the vectors are linearly independent.

Let A be an m × n matrix. In Section 1.4 we posed the question, “When is the system AX = B solvable for all B ∈ R^m?” We can now answer this question. From Theorem 1.8 on page 76, the set of B for which this equation is solvable is the column space. Since the column space is contained in R^m, it can equal all R^m only if it is m-dimensional. Thus, we arrive at the following theorem.

# Theorem 2.16 Let A be an m × n matrix. The equation AX = B is solvable for all B ∈ R^m if and only if rank A = m.

Proof. As explained preceding the statement of the theorem, if AX = B is solvable for all B ∈ R^m, then the column space of A is R^m and hence, m-dimensional. Thus, rank A = m.

Conversely, if rank A = m, its column space contains m linearly independent vectors. These vectors span R^m due to Theorem 2.8 on page 119. Hence every B in R^m belongs to the column space. Thus, AX = B is solvable for all B in R^m.

From the translation theorem (Theorem 1.10 on page 80), the general solution to AX = B is a translate of the nullspace. Hence, the dimension of the nullspace measures the size of the solution set. We refer to this dimension as the nullity of A: