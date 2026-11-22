+   • It is specifically NOT indicated for problems where the residuals are small or zero. Thus it excludes many approximation problems.

+   • It frequently fails to find a solution to problems that other methods solve easily, giving a cryptic “singular gradient” error message.

+   • Bounds on parameters require the use of the “port” algorithm. Unless this is specified, bounds are ignored.

+   • Because the solution object from `nls()` is complicated, extracting information from it can be error prone. Some of this output (e.g., “achieved convergence tolerance”) is not fully explained.

# ## 6.4.1 Small residuals

The `nls()` manual is specific in warning that it should not be used for problems with “artificial “zero-residual” data.” In such cases, the manual suggests adding some noise to the data. As we have seen, nonlinear equations problems give rise to zero-residual nonlinear least squares problems, as do certain approximation and interpolation problems, where adding noise destroys the value of the solutions. The restriction with `nls()` arises because of software design choices rather than fundamental algorithmic reasons. While the implementation choices for `nls()` may be sensible in the context of traditional statistical estimation, they are unhelpful to general users.

In fact, the nonlinear least squares problem is generally well defined when the residuals are small or zero. The difficulty for `nls()` comes not from the Gauss–Newton method, but rather the particular relative offset convergence test (Bates and Watts, 1981). This tries to compare the change in parameters to a measure that is related to the size of the residuals, essentially dividing zero by zero. In an appropriate context, the Bates–Watts convergence test is a “very good idea,” and I decided to incorporate a version of this test in `nlmrt` while writing this section. However, far from all nonlinear least squares problems fit its assumptions. I am, in fact, surprised `nls()` does not appear to offer a way to simply select a more mundane convergence test.

Packages `nlmrt` and `minpack.lm` have ways to select suitable termination criteria when the residuals are very small. In `nlmrt`, the functions `nlxb()` and `nlbfb()` allow the `control` list elements `rofftest` and `smallsstest` to be set `FALSE`. The first choice turns off the relative offset test, thereby trying harder to find a minimum. The second choice ignores a test of the size of the sum of squares. If we expect our residuals to be somewhere in the scale of 1 to 10, a very small sum of squares would imply we are finished, and keeping the default test for a small sum of squares makes sense. For problems where our fit could be exact, we should turn off this termination condition.