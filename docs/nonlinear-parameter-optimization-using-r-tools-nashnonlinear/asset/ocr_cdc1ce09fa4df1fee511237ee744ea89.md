```
z <- c(10, -3, 0, 1)
simpol <- function(x) {
  # calculate polynomial z at x
  zz <- c(10, -3, 0, 1)
  ndeg <- length(zz) - 1 # degree of polynomial
  val <- zz[ndeg + 1]
  for (i in 1:ndeg) {
    val <- val * x + zz[ndeg - i + 1]
  }
  val
}
tint <- c(-5, 5)
cat("roots of polynomial specified by ")
## roots of polynomial specified by
print(z)

## [1] 10 -3 0 1

require(polynom)
allroots <- polynroot(z)
print(allroots)

## [1] 1.3064+1.4562i -2.6129+0.0000i 1.3064-1.4562i

cat("single root from uniroot on interval ", tint[1], ",", tint[2], "\n")
## single root from uniroot on interval -5 , 5

rtl <- uniroot(simpol, tint)
print(rtl)

## $root
## [1] -2.6129
## 
## $f.root
## [1] 2.5321e-06
## 
## $iter
## [1] 9
## 
## $estim.prec
## [1] 6.1039e-05
```

Here we see that uniroot does a perfectly good job of finding the real root of this cubic polynomial. It will not, however, solve the simple polynomial

$y(x) = (x - 4)^2$ (4.7)

because both the roots are at 4 and the function never crosses the y-axis. uniroot() insists on having a starting interval where the function has opposite