the length of the sub-intervals such that the numerical approximation of the integral converges to the integral in (9.1).

For example, in a rectangular quadrature we would simplify the function over each sub-interval by assuming that the area of the function is a rectangle in the sub-interval. This is equivalent to assuming the value of the function, f(x*), is constant over the sub-interval, as the following chart highlights:

![](bbox=[0.205, 0.21, 0.795, 0.435])

Examples of rectangular quadratures are the left-point, mid-point and right-point rules, each of which are explained below:

+   - Left-Point Rule: assume the function, f(x) takes on a constant value corresponding to the value at the left hand side of the sub-interval, that is:
+   
+     \( I(f) = \sum_{i=1}^{M} w_i f(x_{k-1}) \) (9.3)
+   
+   - Right-Point Rule: assumed to take on the value at the right hand side of the sub-interval, that is:
+   
+     \( I(f) = \sum_{i=1}^{M} w_i f(x_k) \) (9.4)
+   
+   - Mid-Point Rule: assumed to take on the value at the mid-point of the sub-interval, that is:
+   
+     \( I(f) = \sum_{i=1}^{M} w_i f \left( \frac{x_k + x_{k-1}}{2} \right) \) (9.5)

Where in each equation \( w_i = \frac{b-a}{M} \) is set to reflect the equally spaced node grid specified above. Clearly, as we increase M we are increasing the number of sub-intervals in our approximation, and a result we expect our approximation to become more