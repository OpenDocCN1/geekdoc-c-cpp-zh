# TABLE PT5.5 Summary of important information presented in Part Five.

| Method | Formulation | Graphical Interpretation | Errors |
| :--- | :--- | :--- | :--- |
| Linear regression | \( y = a_0 + a_1 x \)
where \( a_1 = \frac{n \sum x_i y_i - \sum x_i \sum y_i}{n \sum x_i^2 - (\sum x_i)^2} \)
\( a_0 = \bar{y} - a_1 \bar{x} \) | [Graph: Scatter plot with regression line] | \( S_{y/x} = \sqrt{\frac{S_r}{n-2}} \)
\( r^2 = \frac{S_t - S_r}{S_t} \) |
| Polynomial regression | \( y = a_0 + a_1 x + \dots + a_m x^m \)
(Evaluation of a's equivalent to solution
of m + 1 linear algebraic equations) | [Graph: Curve fitting data points] | \( S_{y/x} = \sqrt{\frac{S_r}{n - (m + 1)}} \)
\( r^2 = \frac{S_t - S_r}{S_t} \) |
| Multiple linear regression | \( y = a_0 + a_1 x_1 + \dots + a_k x_k \)
(Evaluation of a's equivalent to solution
of m + 1 linear algebraic equations) | [Graph: 3D plot with plane and points] | \( S_{y/x} = \sqrt{\frac{S_r}{n - (m + 1)}} \)
\( r^2 = \frac{S_t - S_r}{S_t} \) |
| Newton's divided-difference interpolating polynomial* | \( f_2(x) = b_0 + b_1(x - x_0) + b_2(x - x_0)(x - x_1) \)
where \( b_0 = f[x_0] \)
\( b_1 = f[x_1, x_0] \)
\( b_2 = f[x_2, x_1, x_0] \) | [Graph: Curve segment] | \( R_2 = (x - x_0)(x - x_1)(x - x_2) \frac{f'''(\xi)}{6} \)
or
\( R_2 = (x - x_0)(x - x_1)(x - x_2) f[x_2, x_1, x_0, x_0] \) |
| Lagrange interpolating polynomial* | \( f_2(x) = f(x_0) \left( \frac{x - x_1}{x_0 - x_1} \right) \left( \frac{x - x_2}{x_0 - x_2} \right) \)
\( + f(x_1) \left( \frac{x - x_0}{x_1 - x_0} \right) \left( \frac{x - x_2}{x_1 - x_2} \right) \)
\( + f(x_2) \left( \frac{x - x_0}{x_2 - x_0} \right) \left( \frac{x - x_1}{x_2 - x_1} \right) \) | [Graph: Curve segment] | \( R_2 = (x - x_0)(x - x_1)(x - x_2) \frac{f'''(\xi)}{6} \)
or
\( R_2 = (x - x_0)(x - x_1)(x - x_2) f[x_2, x_1, x_0, x_0] \) |
| Cubic splines | A cubic:
\( a x^3 + b x^2 + c x + d \);
is fit to each interval between knots.
First and second derivatives are
equal at each knot | [Graph: Spline curves with knots] | |