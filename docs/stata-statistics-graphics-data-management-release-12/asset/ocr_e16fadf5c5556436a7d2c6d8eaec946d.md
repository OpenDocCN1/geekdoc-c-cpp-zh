accepts two arguments, a complex scalar and a real scalar that define a generalized eigenvalue. onlyreal() returns 1 if the generalized eigenvalue is finite and real; it returns zero otherwise.

```
: real scalar onlyreal(complex scalar w, real scalar b)
> {
>     if (w==0) return(0)
>     if (Im(w)/b==0) return(1)
>     return(0)
> }
: gschurdgroupy(A, B, &onlyreal(), T=, R=, U=, V=, v=, u=, b=, m=.)
```

We obtain

: T

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 12.99313938 | 8.19798168 | 6.285710813 | 5.563547054 |
| 2 | 0 | -5.952366071 | -1.473533834 | 2.750066482 |
| 3 | 0 | 0 | -2.015830885 | 3.892051743 |
| 4 | 0 | 0 | 6.337230739 | 1.752690714 |

: R

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 4.406836593 | 2.267479575 | -6.745927817 | 1.720793701 |
| 2 | 0 | 10.18086202 | -2.253089622 | 5.74882307 |
| 3 | 0 | 0 | -12.8704891 | 0 |
| 4 | 0 | 0 | 0 | 9.652818299 |

: W

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 12.9931394 | -5.95236607 | .36499234+1.63500766i | .36499234-1.63500766i |

: b

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 4.406836593 | 10.18086202 | 3.694083258 | 3.694083258 |

: w/b

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 2.94840508 | -.584662287 | .098804679+ .442601735i | .098804579- .442601735i |

m contains the number of real, generalized eigenvalues

```
: m
2
```