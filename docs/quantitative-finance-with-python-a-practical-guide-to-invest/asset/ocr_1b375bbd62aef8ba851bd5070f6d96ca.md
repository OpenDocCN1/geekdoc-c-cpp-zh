# 13.5.4 Optimization

Optimization is a natural alternative to bootstrapping as it provides us more flexibility to balance the fit of market data to other desirable properties, such as obtaining a smooth, economically sensible curve. A brief introduction to the theory of optimization, such as first and second-order conditions, was covered in chapter 9. In the context of yield curve construction, our goal is to apply these optimization techniques to find the best representation of the yield curve for a given set of market data. This could be done by trying to match all the traded quantities exactly as constraints in the optimization, or alternatively could be formulated as a least squares fit to the data without requiring all data matches exactly. To formulate an optimization problem in this context, we begin by specifying a parameterization of the yield curve. As an example, we could break the term structure into distinct, non-overlapping segments and assume that forward rates are piecewise constant in each interval.

To proceed, let's define an optimization function Q(f) that will minimize the distance between market and model rates.

```
Q(f) = \sum_{j=1}^{m}(R_j - \hat{R}_j)^2 \quad (13.20)
```

where m is the number of benchmark instruments. R_j is the market rate of instrument j and \hat{R}_j is the model rate of the same instrument. Remember that these benchmark instruments may be a swaps, Eurodollar, or FRAs, but that in each case we were able to formulate the pricing equation in terms of the instantaneous forward rate process. Clearly, we will want to minimize the objective function we have defined, Q(f).

A first approach might be to assume that the instantaneous forward rate process, f(t), is a non-overlapping, piecewise constant function. While this would work, it would have potential unintended side effects such as discontinuities in the forward rate processes along the edges of each interval. Alternatively, we might prefer a method that assures us that the function f(s), and certain derivatives are continuous. It turns out this is possible via spline and b-spline functions, which have some attractive properties that will ensure a smooth curve with continuous derivatives. More information on using splines and b-splines in yield curve construction can be found in [9].

In addition to fitting to a set of market data, we also may want to add a term to our objective function ensuring smoothness of our curve (eliminating the jaggedness of forward rates we might see otherwise). This will help us balance the trade-off between fit to market data and an intuitive, sensible shape of the yield curve. A common regularization term is a Tikhonov Regularizer, which minimizes the curvature of the function:

```
R(\lambda, f) = \lambda \int_0^T \frac{\partial^2 f(t)}{\partial t^2} dt \quad (13.21)
```

where \lambda is a constant denoted the weight on the smoothness term and Q is the value of the regularization term. This function, R(\lambda, f) would then be an auxiliary term that is added to the objective function Q(f) defined above.