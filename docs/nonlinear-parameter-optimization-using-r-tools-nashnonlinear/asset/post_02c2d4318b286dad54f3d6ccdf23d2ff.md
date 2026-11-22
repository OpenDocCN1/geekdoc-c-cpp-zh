
## 3.9 Derivative approximations when there are constraints

Whatever approach to derivatives is chosen, the situation is seriously magnified when there are bounds or other constraints on the parameters. In principle, we can simply project gradients onto a surface tangential to the constraint. In practice, our methods must discover if they are on or very close to a constraint surface. For my own sanity, I will not attempt to define “very close” in this context.

Worse, if we are using numerical approximations to derivatives, the computations can step out of bounds. Consider the expression for the derivative of the univariate function $f(x)$ used above in the forward approximation

$f'(x) = \frac{f(x+h) - f(x)}{h}$ (3.4)

The issue for software development is that x can be in bounds when x + h is not, so we need to include checks for constraint violation as well as special code for an alternate computation of the derivative approximation. I have never seen programs that do this. The concept is fairly simple, but the actual code would be very long and detailed.

The step noted as dangerous in the above code chunk presents a challenge to programmers primarily because it imposes quite severe overheads. First, we must check *whether* the step taken for the ith element of the gradient crosses a bound, and if it does, we must then work out how to best approximate the gradient. For example, the code above uses a *forward* approximation because we add the axial step to the parameter vector. But equally simple are backward approximations based on subtracting the step and then using

```
tdf <- (fbase - myfn(dx, ...))/teps[1].
```

## 3.10 Scaling of parameters and function

Scaling of parameters for user-written functions, and occasionally, the scale of the computed function, are another issue that affects optimization computations. When users are aware of scaling, they are generally able to provide appropriate adjustments of parameters and functions. Automatic scaling is not trivial for nonlinear optimization because an essential feature of nonlinearity is that there is different scaling in different regions of the parameter space. Once again, this merits its own treatment in Chapter 17.

## 3.11 Normal ending of computations

How do we know if our computations are satisfactory? Answering this leads us to the thorny issues of **optimality tests** and **program performance**. Almost every piece of code to perform function minimization has its own particular tests for **termination** – often misidentified as **convergence**. As we have noted, Programs terminate, while algorithms (maybe?) converge.

Optimality tests almost always have some relation to the well-known KKT conditions (Gill et al. 1981), but there are many approximations and shortcuts used, so it is useful to be able to actually compute the final gradient and the final Hessian. We want the gradient to be “small” and the Hessian to be “positive definite,” but the meaning of these concepts in the context of real problems in floating point arithmetic are far from cut and dried. There is more on this subject in Chapter 19.

## 3.12 Termination tests – abnormal ending

It is very very common that optimization programs do not exit because a satisfactory answer has been found. Instead, they often return control to a calling program because too much effort has been expended, as measured by time, function evaluations, gradient evaluations, or “iterations.” The last measure is unfortunate in that it is unusual to find clear, consistent documentation of what constitutes an “iteration” for a particular method.

Beyond reasons of too much effort, optimization programs may stop for a variety of reasons that are particular to the methods themselves. Let us consider one example.

R’s optim() function includes a Nelder–Mead polytope minimizer based on the version in my book (Nash, 1979). This method, as mentioned in Section 2.10.3, takes a preliminary polytope (or simplex) made up of n + 1 points in n-space and modifies it according to various rules. One of these rules is called SHRINK, and it shifts n of the points toward the point with the lowest function value.

One would assume that a volume measure of the polytope would be reduced in this operation, but when I was developing the code (in BASIC on a machine with between 4K and 8K of memory for program and data, and very unsatisfactory arithmetic), I noticed that sometimes the polytope volume measure would not decrease because of rounding errors. This was generally when the polytope had collapsed onto a point that was quite often a good approximation to the minimum. Because of the possibility that the SHRINK operation did not achieve its purpose, I calculated size measures before and after the operation, making failure to reduce the polytope volume a reason to exit, as otherwise the program would cycle continuously, trying and failing to shrink the polytope.

## 3.13 Output to monitor progress of calculations

For large calculations, it is helpful to be able to monitor the progress of the calculations. I like to periodically see the best function value found so far and some measures of function or gradient calculations. The volume of such output is controlled by setting an appropriate option. Unfortunately, there are many names and types for such options. trace is a common choice of name, but it can be either a logical or an integer quantity, depending on the optimizer. There are many other names. If you are using just one method, this is hardly worth thinking about, but if you want to try different methods, the syntax changes are a large nuisance.

The volume and selection of quantities output vary greatly across optimization codes. This lack of consistency is partly due to the internals of the optimizers. However, it makes comparisons between methods much more tedious than it might be if the progress information were consistent across many optimizers. This is one of the major motivations of `optimx`.

## 3.14 Output of the optimization results

When optimization programs have finished, even via a successful termination, the returned information may vary considerably across methods. Standardization of output was another goal of the `optimx` wrapper, and we have put in quite a lot of work to provide useful and consistent output, but there are still some awkward structures. A lot of work has been put in (thanks especially to Gabor Grothendieck) to provide tools to access the returned results from `optimx`. Similar issues exist for most large `R` packages that wrap several related tools.

Note that in many cases, we only want the optimal parameters. However, it is almost always worthwhile doing some examination – either automated or manual – of the function value as well as some indicator of the likely acceptability of the solution such as the KKT tests.

In rarer instances, it is important to provide the **trajectory** of the optimization. This is the set of points, possibly augmented by the function value, which mark iterations or other recognized steps in our methods. This is quite distinct from the needs of different applications for particular information to be returned or saved, which might, as we have suggested, be only the parameters and perhaps the function value and a completion code. By contrast, the trajectory might lead to an unsatisfactory “answer.” What we want to know is how, and eventually why, the method got to this answer.

## 3.15 Controls for the optimizer

Most packages and functions include a “control” list, often called `control`. In `R` this list may be used to provide tolerances for convergence tests, indicators of the level of output to be provided, algorithms for computing derivatives, and similar options. Users can generally comprehend the general purpose of these controls, even if they lack the understanding to use them to best advantage.

Much more difficult for nonspecialists are controls that alter the behavior of the optimizer methods. A relatively comprehensible example of this is the pair of controls used to increase or decrease the so-called Marquardt parameter in the Levenberg–Marquardt approach to nonlinear least squares. `lmbda` safeguards the Gauss–Newton search direction calculation by essentially mixing a steepest-descent component into the Gauss–Newton search direction. However, if it is too large, there is usually a slowing of progress toward a minimum. The tactic to try to work around this possibility is to decrease the Marquardt parameter `lmbda`, for example, multiply it by 0.4, when we improve (that is, decrease) the sum of squares function, and increase it, for example, by a factor of 10, when we
