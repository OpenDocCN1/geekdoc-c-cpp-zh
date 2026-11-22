![](bbox=[0.423, 0.063, 0.783, 0.613])

FIGURE 27.3 The shooting method: [a] the first “shot,” [b] the second “shot,” and [c] the final exact “hit.”

**Nonlinear Two-Point Problems.** For nonlinear boundary-value problems, linear interpolation or extrapolation through two solution points will not necessarily result in an accurate estimate of the required boundary condition to attain an exact solution. An alternative is to perform three applications of the shooting method and use a quadratic interpolating polynomial to estimate the proper boundary condition. However, it is unlikely that such an approach would yield the exact answer, and additional iterations would be necessary to obtain the solution.

Another approach for a nonlinear problem involves recasting it as a roots problem. Recall that the general form of a root problem is to find the value of x that makes the