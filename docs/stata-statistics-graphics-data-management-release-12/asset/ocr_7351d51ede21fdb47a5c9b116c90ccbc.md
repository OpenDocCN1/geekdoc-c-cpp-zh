# [M-5] select() — Select rows or columns

# Syntax

```
transformic matrix select(transformic matrix X, real vector v)
void st_select(A, transformic matrix X, real vector v)
```

# Description

select(X, v) returns X

1. omitting the rows for which v[j]==0 (v a column vector) or
2. omitting the columns for which v[j]==0 (v a row vector).

st_select(A, X, v) does the same thing, except that the result is placed in A and, if X is a view, A will be a view.

# Remarks

Remarks are presented under the following headings:

Examples
Using st_select()

# Examples

+   1. To select rows 1, 2, and 4 of 5 x c matrix X,
+      submat = select(X, (1\1\0\1\0))
+      See [M-2] subscripts for another solution, submat = X[(1\2\4), .].
+   
+   2. To select columns 1, 2, and 4 of r x 5 matrix X,
+      submat = select(X, (1,1,0,1,0))
+      See [M-2] subscripts for another solution, submat = X[, (1,2,4)].
+   
+   3. To select rows of X for which the first element is positive,
+      submat = select(X, X[, 1]:>0)
+   
+   4. To select columns of X for which the first element is positive,
+      submat = select(X, X[1, .]:>0)
+   
+   5. To select rows of X for which there are no missing values,
+      submat = select(X, rowmissing(X):==0)