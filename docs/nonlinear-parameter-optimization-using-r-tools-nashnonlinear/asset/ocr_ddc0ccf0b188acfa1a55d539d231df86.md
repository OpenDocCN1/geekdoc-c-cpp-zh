```
## b1 b2 b3
## [1,] 9.8519 -8.9615 0.89615
## [2,] 10.8846 -9.6998 1.93997
## [3,] 11.8932 -10.4787 3.14361
## [4,] 12.8916 11.2964 4.51856
## [5,] 14.1357 -12.1504 6.07520
## [6,] 15.3722 13.0390 7.82935
## [7,] 16.7621 -13.9534 9.76668
## [8,] 18.2040 -14.8992 11.91213
## [9,] 19.7406 -15.8437 14.25933
## [10,] 21.3730 -16.8050 16.80496
## [11,] 23.1016 -17.7647 19.54122
## [12,] 24.9268 -18.7187 22.46938
svd(JJ)$d
## [1] 86.61282 12.82005 0.33299
grad <- crossprod(JJ, as.vector(myres))
print(as.vector(grad))
## [1] -5045.7 3917.7 -4117.1
```

Note that we need to get the individual parameters out of the vector `pars` or else change the expressions inside the gradient evaluation to extract these values directly. While I believe that it should not be too difficult to use `R` to automate the “copy and paste” and make the appropriate changes, I am not convinced that it is worth the effort.

# 10.5 Simple numerical derivatives

We can approximate derivatives by considering the elementary calculus expressions from which limits yield differentiation. Let us for the moment consider f(x), a function of a single parameter x. That is, using a forward step of h, an approximation to the derivative is

```
d_forward = {f(x + h) - f(x)} / h (10.2)
```

The only awkward issue is the choice of the stepsize h. In calculus, the limit sends this to zero. In practice, we want it to be big enough that f(x + h) has enough digits different from f(x) to allow a good approximation to the true derivative. However, if it is too large, then we may encounter larger scale changes in f(x). As a compromise, I have found that a value computed as

```
h = sqrt(eps) * (abs(x) + sqrt(eps)) (10.3)
```

where eps is the floating point precision – the smallest number such that 1 + eps tests greater than 1 – is a reasonable compromise (Nash, 1979, Chapter 18), but no value can be regarded as universally satisfactory.