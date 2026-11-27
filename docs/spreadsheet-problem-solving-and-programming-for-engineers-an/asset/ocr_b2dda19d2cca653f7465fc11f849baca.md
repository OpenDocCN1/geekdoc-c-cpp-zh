Following the diagram, as the angle \(\theta_1\) is increased from 0 to 180°, the angle \(\theta_2\) responds according to the linkage relationship. The equation that constrains the linkage movement is

\(\overline{AD} = \overline{AB}\cos\theta_1 - \overline{CD}\cos\theta_2 + \sqrt{\overline{BC}^2 - (\overline{CD}\sin\theta_2 - \overline{AB}\sin\theta_1)^2}\)

+   a. For the following values, set up a spreadsheet to solve for \(\theta_2\), given a value of \(\theta_1\), using the bisection method.

\(\overline{AB} = 1.5\text{m}, \overline{BC} = 6\text{m}, \overline{CD} = 3.5\text{m}, \text{and } \overline{AD} = 5\text{m}\)

+   b. Create a case study for \(\theta_1\), from 0 to 180. Make a plot of \(\theta_2\) versus \(\theta_1\) for the solutions.

7.4 As mentioned at the end of Section 7.1.1, false position is a bracketing method that uses a straight line between the points \(\{x_l, f(x_l)\}\) and \(\{x_u, f(x_u)\}\) with the next solution estimate where the line intersects the x axis at \(f(x) = 0\). The value of x at the intersection can be computed with the formula in Figure P7.4. Employing the same approach as for bisection, set up a spreadsheet using false position to compute the root of the spherical tank from Example 7.1 with the parameters and spreadsheet setup patterned after Figure 7.7.

![](bbox=[0.22, 0.54, 0.78, 0.78])

FIGURE P7.4 False position method.

7.5 Van der Waals equation of state for a gas is

\(P = \frac{RT}{\bar{V} - b} - \frac{a}{\bar{V}^2}\)