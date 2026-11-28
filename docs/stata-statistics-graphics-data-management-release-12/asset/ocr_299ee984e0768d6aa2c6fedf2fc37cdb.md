Comments: The memory requirements are now truly impressive because diag(w) is an N × N matrix! That is, the memory requirements are truly impressive when N is large. Part of the power of Mata is that you can write things like invsym(X'diag(w)*X)*X'diag(w)*y and obtain solutions. We do not mean to be dismissive of the traditional approach; we merely wish to emphasize its memory requirements and note that there are alternatives.

# Example 6: Weighted linear regression using cross()

```
: M = w = y = X
: st_view(M, ., "w mpg weight foreign", 0)
: st_subview(M, ., ., 1)
: st_subview(y, M, ., 2)
: st_subview(X, M, ., (3..))
:
: XX = cross(X, X, w, X, 1)
: Xy = cross(X, 1, w, y, 0)
: b = invsym(XX)*Xy
```

Comments: The memory requirements here are no greater than they were in example 4, which this example closely mirrors. We could also have mirrored the logic of example 3:

```
: M = w = y = X
: st_view(M, ., "w mpg weight foreign", 0)
: st_subview(M, ., ., 1)
: st_subview(y, M, ., 2)
: st_subview(X, M, ., (3..))
:
: CP = cross(X, 1, w, M, 1)
: X = CP[1..3, ., ., 1]
: Xy = CP[3..1, ., ., 21]
: b = invsym(XX)*Xy
```

Note how similar these solutions are to their unweighted counterparts. The only important difference is the appearance of w as the middle argument of cross(). Since specifying the middle argument as a scalar 1 is also allowed and produces unweighted estimates, the above code could be modified to produce unweighted or weighted estimates, depending on how w is defined.

# Example 7: Mean of one variable

```
: X = .
: st_view(X, ., "mpg", 0)
: CP = cross(1, 0, X, 1)
: mean = CP[1]/CP[2]
```

Comments: An easier and every bit as good a solution would be

```
: X = .
: st_view(X, ., "mpg", 0)
: mean = mean(X, 1)
```

mean() (see [M-5] mean() ) is implemented in terms of cross(). Actually, mean() is implemented using the quad-precision version of cross(): see [M-5] quadcross(). We could implement our solution in terms of quadcross():