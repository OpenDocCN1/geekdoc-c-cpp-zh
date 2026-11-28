cross(X, w, Z, zc) is similar to cross(X, Z) in that X'Z is returned. In the four-argument case, however, X is augmented on the right with a column of 1s if zc!=0 and Z is similarly augmented if zc!=0. cross(X, 0, Z, 0) is equivalent to cross(X, Z). Z may be specified as a scalar.

cross(X, xc, w, Z, zc) is similar to cross(X, w, Z) in that X'diag(w)Z is returned. As with the four-argument cross(), X is augmented on the right with a column of 1s if zc!=0 and Z is similarly augmented if zc!=0. Both Z and w may be specified as scalars. cross(X, 0, 1, Z, 0) is equivalent to cross(X, Z).

# # Remarks

In the following examples, we are going to calculate linear regression coefficients using b = (X'X)^-1X'y, which means using sum(x/n and variances using n/(n-1) x (sum x^2/n - mean^2). See [M-5] crossdev() for examples of the same calculations made in a more numerically stable way.

The examples use the automobile data. Since we are using the absolute form of the calculation equations, it would be better if all variables had values near 1 (in which case the absolute form of the calculation equations are perfectly adequate). Thus we suggest

+   - sysuse auto
+   - replace weight = weight/1000

Some of the examples use a weight w. For that, you might try

+   - gen w = int(4*runiform())+1

# # Example 1: Linear regression, the traditional way

```
: y = X =
: st_view(y, ., "mpg")
: st_view(X, ., "weight foreign")
:
: X = X, J(rows(X),1,1)
: b = invsym(X'*X)*X'y
```

Comments: Does not handle missing values and uses much memory if X is large.

# # Example 2: Linear regression using cross()

```
: y = X =
: st_view(y, ., "mpg")
: st_view(X, ., "weight foreign")
:
: XX = cross(X,1 , X,1)
: Xy = cross(X,1 , y,0)
: b = invsym(XX)*Xy
```

Comments: There is still an issue with missing values: mpg might not be missing everywhere weight and foreign are missing.