# Diagnostics

C(Z), if Z is complex, literally returns Z and not a copy of Z. This makes execution of C() applied to complex arguments instant.

In C(R, f), the i,j element of the result will be missing anywhere R[i, j] or f[i, j] is missing. For instance, C((1,3,.), (.,2,4)) results in (., 342., .). If R[i,j] and f[i,j] are both missing, then the R[i,j] value will be used; for example, C(.,a, .b) results in .a.

# Also see

+   [M-5] Re() — Extract real or imaginary part

+   [M-4] scalar — Scalar mathematical functions

+   [M-4] utility — Matrix utility functions