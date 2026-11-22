```
coef(wlnls)
## b0 b1 th
## 81.374 102.684 141.910
coef(wlnlsb)
```

However, internally, `nlsxb()` returns the coefficients as `wlnlsb$coefficients`, that is, as a simple element of the solution. By contrast, one needs to extract them from the `nls()` solution object using `wlnls$m$getPars()`. This is a function that appears to be undocumented by the conventional `R` approach of using `?getPars` or `??getPars`. It is visible by `str(wlnls)`. There is also documentation in a web page titled “Create an nlsModel Object” at http://web.njit.edu/all_topics/Prog_Lang_Docs/html/R/manuals/html/nlsModel.html. However, I could not find this page in the main `R` manuals on the www.r-project.org web site. My complaint is not that the information is at all difficult to obtain once the mechanism is known but that finding how to do so requires more digging than it should.

Certainly, as I point out in the Chapter 3, it is difficult to structure the output of complicated tools like `nls()` in a manner that is universally convenient. Knowing how to use functions `getPars()` or `coef(wlnls)`, users can quickly access the information they need. There is yet another possibility in `summary(wlnls)$coefficients[, 1]`.

It is helpful to be able to extract a set of parameters (coefficients) from one solution or model and try it in another solver as a crude check for stability of these estimates or, as in the control parameter `follow.on` in package `optimx`, to be able to run an abbreviated solution process with one solver to get close to a solution and then use another to complete the process. This approach tries to take advantage of differential advantages of different methods.

Unlike `nls()` or `nlsIM` of `minpack.lm`, `nlmrt` tools generally do not return the large nls-style object. In part, this is not only because the `nlmrt` tools are intended to deal with the zero-residual case where some of the parts of the `nlsModel` structure make little sense but also because I prefer a simpler output object. However, as mentioned, there is `wrapnls` that calls `nls()` appropriately (i.e., with bounds) after running `nlsxb()`.

# 6.4 Concerns with `nls()`

`nls()` seems to be designed mainly for nonlinear regression, so it is not entirely suitable for general nonlinear least squares computations. In my view, the following are the main issues, which are sometimes seen in similar codes both in `R` and other systems.