and easiest is to use variance():

```
: N = x = X =
: st_view(M, ., "wpg weight displ", 0)
: st_subview(X, M, ., 1)
: st_subview(W, M, ., (2,1))
: cov = variance(X, W)
```

See [M-5] crossdev() and [M-5] mean().

# Comment concerning cross() and missing values

cross() automatically omits rows containing missing values in making its calculation. Depending on this feature, however, is considered bad style because so many other Mata functions do not provide that feature and it is easy to make a mistake.

The right way to handle missing values is to exclude them when constructing views and subviews, as we have done above. When we constructed a view, we invariably specified fourth argument 0 to st_view(). In formal programming situations, you will probably specify the name of the touse variable you have previously constructed in your ado-file that calls your Mata function.

# Conformability

```
cross(X, xc, w, Z, zc):
        X:   n × v1     or  1 × 1,     1 × 1 treated as if n × 1
        xc:  1 × 1                 (optional)
        w:   n × 1     or  1 × n     or  1 × 1     (optional)
        Z:   n × v2
        zc:  1 × 1                 (optional)
        result:        (v1+(xc!=0)) × (v2+(zc!=0))
```

# Diagnostics

cross(X, xc, w, Z, zc) omits rows in X and Z that contain missing values.

# Also see

+   [M-5] crossdev() — Deviation cross products
+   [M-5] quadcross() — Quad-precision cross products
+   [M-5] mean() — Means, variances, and correlations
+   [M-4] statistical — Statistical functions
+   [M-4] utility — Matrix utility functions