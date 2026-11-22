```
## $root
## [1] 90
##
## $f.root
## [1] -7.50992
##
## $iter
## [1] 19
##
## $estim.prec
## [1] 7.6293e-05
##
##
rz <- zeroin(myatan, tint)
rz
## $root
## [1] 90
##
## $f.root
## [1] -6152991027
##
## $iter
## [1] 9
##
## $estim.prec
## [1] 9.3132e-09
##
## $maxit
## [1] 30
##
rr <- zeroin(myatan, tint)
## Warning: Final function magnitude > 0.5 * max(abs(f[lbound]), abs(f[ubound]))
rr
## $root
## [1] 100
##
## $f.root
## [1] -5.6713
##
## $iter
## [1] 0
##
## $f.count
## [1] 6
##
rn80 <- newtld(sytan, gytan, 80)
rn80
## $root
## [1] 0
##
## $f.root
## [1] -5.6395e-29
##
## $iter
## [1] 8
```