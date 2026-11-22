required to calculate \( k_{max} \) and \( K \) from this empirical data. This is accomplished by inverting Eq. (20.3) in a manner similar to Eq. (17.17) to yield

\(\frac{1}{k} = \frac{K+f}{k_{max}f} = \frac{K}{k_{max}}\frac{1}{f} + \frac{1}{k_{max}}\) (20.4)

By this manipulation, we have transformed Eq. (20.3) into a linear form, that is, \( 1/k \) is a linear function of \( 1/f \), with slope \( K/k_{max} \) and intercept \( 1/k_{max} \). These values are plotted in Fig. 20.2.

Because of this transformation, the linear least-squares procedures described in Chap. 17 can be used to determine \( k_{max} = 1.23 \, \text{day}^{-1} \) and \( K = 22.18 \, \text{mg/L} \). These results combined with Eq. (20.3) are compared to the untransformed data in Fig. 20.3, and when substituted into the model in Eq. (20.1), give

\(\frac{dp}{dt} = 1.23 \frac{f}{22.18 + f} p\) (20.5)

Note that the fit yields a sum of the squares of the residuals (as computed for the untransformed data) of 0.001305.

Equation (20.5) can be solved using the theory of differential equations or numerical methods discussed in Chap. 25 when \( f(t) \) is known. If \( f \) approaches zero as \( p \) becomes large, then \( dp/dt \) approaches zero and the population stabilizes.

The linearization of Eq. (20.3) is one way to evaluate the constants \( k_{max} \) and \( K \). An alternative approach, which fits the relationship in its original form, is the nonlinear regression described in Sec. 17.5. Figure 20.4 shows how the Excel Solver tool can be used to estimate the parameters with nonlinear regression. As can be seen, a column of predicted values is developed based on the model and the parameter guesses. These are used to

![](bbox=[0.015, 0.595, 0.715, 0.945])