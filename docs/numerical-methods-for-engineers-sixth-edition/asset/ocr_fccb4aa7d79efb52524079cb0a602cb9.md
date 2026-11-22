# 9.3.2 Round-Off Errors

Even though the solution in Example 9.5 was close to the true answer, there was a slight discrepancy in the result for $x_1$ (Eq.9.5.10). This discrepancy, which amounted to a relative error of $-0.00043$ percent, was due to our use of six significant figures during the computation. If we had used more significant figures, the error in the results would be reduced further. If we had used fractions instead of decimals (and consequently avoided round-off altogether), the answers would have been exact. However, because computers carry only a limited number of significant figures (recall Sec. 3.4.1), round-off errors can occur and must be considered when evaluating the results.

The problem of round-off error can become particularly important when large numbers of equations to be solved. This is due to the fact that every result is dependent on previous results. Consequently, an error in the early steps will tend to propagate—that is, it will cause errors in subsequent steps.

Specifying the system size where round-off error becomes significant is complicated by the fact that the type of computer and the properties of the equations are determining factors. A rough rule of thumb is that round-off error may be important when dealing with 100 or more equations. In any event, you should always substitute your answers back into the original equations to check whether a substantial error has occurred. However, as discussed below, the magnitudes of the coefficients themselves can influence whether such an error check ensures a reliable result.

# 9.3.3 Ill-Conditioned Systems

The adequacy of the solution depends on the condition of the system. In Sec. 9.1.1, a graphical depiction of solution condition was developed. As discussed in Sec. 4.2.3, well-conditioned systems are those where a small change in one or more of the coefficients results in a similar small change in the solution. Ill-conditioned systems are those where small changes in coefficients result in large changes in the solution. An alternative interpretation of ill-conditioning is that a wide range of answers can approximately satisfy the equations. Because round-off errors can induce small changes in the coefficients, these artificial changes can lead to large solution errors for ill-conditioned systems, as illustrated in the following example.

# EXAMPLE 9.6 Ill-Conditioned Systems

Problem Statement. Solve the following system:

```
$x_1 + 2x_2 = 10$ (E9.6.1)
$1.1x_1 + 2x_2 = 10.4$ (E9.6.2)
```

Then, solve it again, but with the coefficient of $x_1$ in the second equation modified slightly to 1.05.

Solution. Using Eqs. (9.10) and (9.11), the solution is

```
$x_1 = \frac{2(10) - 2(10.4)}{1(2) - 2(1.1)} = 4$
```