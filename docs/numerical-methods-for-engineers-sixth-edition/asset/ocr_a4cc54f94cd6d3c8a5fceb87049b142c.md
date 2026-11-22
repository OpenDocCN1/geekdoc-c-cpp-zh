# PT6.4 TRADE-OFFS

TABLE PT6.4 provides a summary of the trade-offs involved in numerical integration or quadrature. Most of these methods are based on the simple physical interpretation of an integral as the area under a curve. These techniques are designed to evaluate the integral of two different cases: (1) a mathematical function and (2) discrete data in tabular form.

The Newton-Cotes formulas are the primary methods discussed in Chap. 21. They are applicable to both continuous and discrete functions. Both closed and open versions of these formulas are available. The open forms, which have integration limits that extend beyond the range of the data, are rarely used for the evaluation of definite integrals. However, they have utility for the solution of ordinary differential equations and for evaluating improper integrals.

The closed Newton-Cotes formulas are based on replacing a mathematical function or tabulated data by an interpolating polynomial that is easy to integrate. The simplest version is the trapezoidal rule, which is based on taking the area below a straight line joining adjacent values of the function. One way to improve the accuracy of the trapezoidal rule is to divide the integration interval from a to b into a number of segments and apply the method to each segment.

Aside from applying the trapezoidal rule with finer segmentation, another way to obtain a more accurate estimate of the integral is to use higher-order polynomials to connect

TABLE PT6.4 Comparison of the characteristics of alternative methods for numerical integration.
The comparisons are based on general experience and do not account for the behavior of special functions.

| Method | Data Points Required for One Application | Data Points Required for n Applications | Truncation Error | Application | Programming Effort | Comments |
|---|---|---|---|---|---|---|
| Trapezoidal rule | 2 | n + 1 | ~-h³/12 f(ξ) | Wide | Easy | |
| Simpson's 1/3 rule | 3 | 2n + 1 | ~-h⁵/90 f(iv) | Wide | Easy | |
| Simpson's 3/8 rule (1/3 and 3/8) | 3 or 4 | ≥3 | ~-h⁵/90 f(iv) | Wide | Easy | |
| Higher-Order Newton-Cotes | ≥5 | N/A | ~-h^(k+2) f^(k) | Rare | Easy | |
| Romberg integration | 3 | | Requires f(x) be known | Moderate | Inappropriate for tabular data | |
| Gauss quadrature | ≥2 | N/A | Requires f(x) be known | Easy | Inappropriate for tabular data | |