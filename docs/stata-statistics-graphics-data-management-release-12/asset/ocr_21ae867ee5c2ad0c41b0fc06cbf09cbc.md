# Remarks

# Example 1

You have the following data:

| v1 | v2 |
|---|---|
| 22 | 29 |
| 17 | 33 |
| 21 | 26 |
| 20 | 32 |
| 16 | 35 |

You wish to do an exact permutation test for the correlation between v1 and v2.

That is, you wish to (1) calculate the correlation between v1 and v2—call that value r—and then (2) calculate the correlation between v1 and v2 for all permutations of v1, and count how many times the result is more extreme than r.

For the first step,

```
: X = (22, 29 \
> 17, 33 \
> 21, 26 \
> 20, 32 \
> 16, 35)
:
: correlation(X)
[symmetric]
                 1        2
  +---------------------+
1 |  1                |
2 |  -.8468554653   1  |
  +---------------------+
```

The correlation is –.846855. For the second step,

```
: V1 = X[1]
: V2 = X[,2]
: num = den = 0
: info = cpermutesetup(V1)
: while ((V1=cpermute(info))' != J(0,1,.)) {
>   rho = correlation((V1,V2))[2,1]
>   if (rho<=-.8468 | rho>=.8468) num++
>   den++
> }
: (num, den, num/den)
```

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 13 | 120 | .108333333 |

Of the 120 permutations, 13 (10.8%) were outside .846855 or –.846855.