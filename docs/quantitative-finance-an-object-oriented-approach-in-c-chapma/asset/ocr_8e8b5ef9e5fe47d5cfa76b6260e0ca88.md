![](bbox=[0.18, 0.11, 0.82, 0.27])

Figure 2.4 The TermStructure class hierarchy

exact fit is not unique). Consequently, there was no need to override this virtual member function in any of the derived classes in the class hierarchy in Figure 2.4.

However, given specific knowledge of the interpolation scheme, efficient calibration methods are available, especially when an exact fit is possible. For basic interpolation schemes, 44 which calculate B(t, T) for Ti < T < Ti+1 using only B(Ti) and B(Ti+1), an exact fit can be achieved by a bootstrap technique, fitting first the shortest zero coupon bond B(t, Ti) to the market value of the shortest cashflow, then fitting B(t, T2) (given B(t, Ti)) to the second shortest cashflow, and so on. This requires only a one-dimensional root search in each step: In the i-th step, all future payments in the i-th cashflow that occur at or before Ti+1 are discounted based on the (now given) discount factors B(t, T0) = 1, B(t, Ti), ..., B(t, Ti-1) and the interpolated values between them. The task, therefore, is to find a B(t, T) such that the payments in the i-th cashflow, which occur between Ti-1 and Ti, when discounted by B(t, Ti) and any required interpolated discount factors, bring the total net present value of the cashflow to equal its market value. This is implemented as the member function

```
void bootstrap(std::vector<DeterministicCashflow>
               cashflows,
               double eps = 1E-12);
```

in TSBootstrap, the abstract base class of all term structures to which this method of fitting is applicable.

In the case of maximum smoothness interpolation, implemented in TSMaxSmooth, getting an exact fit is somewhat more involved. Fitting the spline coefficients to zero coupon bond prices in the constructor

44 For example, log-linear interpolation of zero coupon bond prices (2.96) or linear interpolation of continuously compounded yields (2.97).