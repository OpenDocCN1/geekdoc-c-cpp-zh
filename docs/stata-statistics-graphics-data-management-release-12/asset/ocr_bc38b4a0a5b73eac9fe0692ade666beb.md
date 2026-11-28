# Tolerance

The default tolerance used is

```
eta = (1e-13)*trace(abs(U))/n
```

where U is the upper-triangular matrix of the LU decomposition of A: n x n. A is declared to be singular if any diagonal element of U is less than or equal to eta.

If you specify tol > 0, the value you specify is used to multiply eta. You may instead specify tol <= 0, and then the negative of the value you specify is used in place of eta; see [M-1] tolerance.

So why not specify tol = 0? You do not want to do that because, as matrices become close to being singular, results can become inaccurate. Here is an example:

```
: rseed(12345)
: A = lowertriangle(runiform(4,4))
: A[3,3] = 1e-15
: trux = uniform(4,1)
: b = A*trux
: /* The above created an Ax=b problem, and we have placed the true
> value of x in trux. We now obtain the solution via lusolve()
> and compare trux with the value obtained:
> */
: x = lusolve(A, b, 0)
: trux, x
```

| 1 | .7997150919 | .7997150919 |
| 2 | .9102488109 | .9102488109 |
| 3 | .442547489 | .3593109488 |
| 4 | .766650276 | .8337468202 |

<- The discussed numerical instability can cause this output to vary a little across different computers.

We would like to see the second column being nearly equal to the first—the estimated x being nearly equal to the true x—but there are substantial differences.

Even though the difference between x and xtrue is substantial, the difference between them is small in the prediction space:

```
: A*x-b, A*x-b
```

| 1 | 0 | -2.77656e-17 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |

What made this problem so difficult was the line A[3,3] = 1e-15. Remove that and you would find that the maximum difference between x and trux would be 2.22045e-16.

The degree to which the residuals A*x-b are a reliable measure of the accuracy of x depends on the condition number of the matrix, which can be obtained by [M-1] cond(), which for A, is 2.32984e+15. If the matrix is well conditioned, small residuals imply an accurate solution for x. If the matrix is ill conditioned, small residuals are not a reliable indicator of accuracy.

Another way to check the accuracy of x is to set tol = 0 and to see how well x could be obtained were x = x: