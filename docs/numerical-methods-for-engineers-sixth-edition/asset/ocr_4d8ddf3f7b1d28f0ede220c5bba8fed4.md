where \(\alpha_3\) and \(\beta_3\) are constant coefficients. This model has wide applicability in all fields of engineering. As depicted in Fig. 17.9b, the equation (for \(\beta_2 \neq 0\) or 1) is nonlinear.
A third example of a nonlinear model is the saturation-growth-rate equation [recall Eq. (E17.3.1)]

\(y = \alpha_1 \frac{x}{\beta_3 + x}\) (17.14)

where \(\alpha_1\) and \(\beta_3\) are constant coefficients. This model, which is particularly well-suited for characterizing population growth rate under limiting conditions, also represents a nonlinear relationship between \(y\) and \(x\) (Fig. 17.9c) that levels off, or “saturates,” as \(x\) increases.

Nonlinear regression techniques are available to fit these equations to experimental data directly. (Note that we will discuss nonlinear regression in Sec. 17.5.) However, a simpler alternative is to use mathematical manipulations to transform the equations into a linear form. Then, simple linear regression can be employed to fit the equations to data.

For example, Eq. (17.12) can be linearized by taking its natural logarithm to yield

\(\ln y = \ln \alpha_1 + \beta_1 \ln e\)

But because \(e = 1\),

\(\ln y = \ln \alpha_1 + \beta_1 x\) (17.15)

Thus, a plot of \(\ln y\) versus \(x\) will yield a straight line with a slope of \(\beta_1\) and an intercept of \(\ln \alpha_1\) (Fig. 17.9d).

Equation (17.13) is linearized by taking its base-10 logarithm to give

\(\log y = \beta_2 \log x + \log \alpha_2\) (17.16)

Thus, a plot of \(\log y\) versus \(\log x\) will yield a straight line with a slope of \(\beta_2\) and an intercept of \(\log \alpha_2\) (Fig. 17.9e).

Equation (17.14) is linearized by inverting it to give

\(\frac{1}{y} = \frac{\beta_3}{\alpha_3} \frac{1}{x} + \frac{1}{\alpha_3}\) (17.17)

Thus, a plot of \(1/y\) versus \(1/x\) will be linear, with a slope of \(\beta_3/\alpha_3\) and an intercept of \(1/\alpha_3\) (Fig. 17.9f).

In their transformed forms, these models can use linear regression to evaluate the constant coefficients. They could then be transformed back to their original state and used for predictive purposes. Example 17.4 illustrates this procedure for Eq. (17.13). In addition, Sec. 20.1 provides an engineering example of the same sort of computation.

# EXAMPLE 17.4 Linearization of a Power Equation

Problem Statement. Fit Eq. (17.13) to the data in Table 17.3 using a logarithmic transformation of the data.

Solution. Figure 17.10a is a plot of the original data in its untransformed state. Figure 17.10b shows the plot of the transformed data. A linear regression of the log-transformed data yields the result

\(\log y = 1.75 \log x - 0.300\)