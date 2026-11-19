If \(\lambda_1 = 0\), we get from (2.24) and (2.26) and then from (2.25) and (2.27)

\(\begin{aligned} 0 &= 2(x_1 - x_2) = \lambda_2 = 2(y_1 - y_2) \Rightarrow x_1 = x_2 \text{ and } y_1 = y_2 = 5 - x_2 = 5 - x_1 \\ &\left| \begin{aligned} 1 &= x_1^2 + y_1^2 = x_1^2 + (5-x_1)^2 = x_1^2 + x_1^2 - 10x_1 + 25 \\ \Rightarrow 1 &= 2\left[x_1^2 - 5x_1 + \frac{25}{2}\right] = 2\left[\left(x_1 - \frac{5}{2}\right)^2 - \frac{25}{4} + \frac{25}{2}\right] \\ \Rightarrow 1 &= 2\left[\left(x_1 - \frac{5}{2}\right)^2 + \frac{25}{4}\right] \ge \frac{25}{2} \end{aligned} \right. \end{aligned}\)

and finally a contradiction. Since \(\lambda_1 \neq 0\), by adding (2.24) and (2.26) on one hand and (2.25) and (2.27) on the other hand, we now get

\(\begin{cases} 2\lambda_1 x_1 + \lambda_2 = 0 \\ 2\lambda_1 y_1 + \lambda_2 = 0 \end{cases} \Rightarrow y_1 = x_1.\)

From (2.24) and (2.25),

\((1 + \lambda_1)x_1 = x_2 \text{ and } (1 + \lambda_1)y_1 = y_2 \Rightarrow y_2 = x_2. \quad (2.30)\)

Therefore,

\(x_1 = y_1 \Rightarrow x_1 = y_1 = \pm \frac{\sqrt{2}}{2} \text{ from (2.28)}\)
\(x_2 = y_2 \Rightarrow x_2 = y_2 = \frac{5}{2} \text{ from (2.29})\)

and there are two cases: either

\(x_1 = y_1 = \frac{\sqrt{2}}{2}, \quad x_2 = y_2 = \frac{5}{2}, \quad f = 2\left(\frac{5 - \sqrt{2}}{2}\right)^2 \Rightarrow \text{distance} = \frac{5\sqrt{2} - 2}{2}\)

or

\(x_1 = y_1 = -\frac{\sqrt{2}}{2}, \quad x_2 = y_2 = \frac{5}{2}, \quad f = 2\left(\frac{5 + \sqrt{2}}{2}\right)^2 \Rightarrow \text{distance} = \frac{5\sqrt{2} + 2}{2}.\)

The Lagrange multipliers theorem yields two candidates for local minima. Since we know that there exists a global minimizer, it is achieved by the point

\(x_1 = y_1 = \frac{\sqrt{2}}{2}, \quad x_2 = y_2 = \frac{5}{2} \text{ and } f = 2\left(\frac{5 - \sqrt{2}}{2}\right)^2 \Rightarrow \text{distance} = \frac{5\sqrt{2} - 2}{2}.\)

The other solution is neither a local minimum nor a local maximum.

# Example 2.6.

Consider \(n \ge 1\) energy plants. The plant \(i\) produces \(p_i\) Watts at the cost of \(c_i(p_i)\)$ as a function of the output power \(p_i\) in Watts. The cost \(c_i = c_i(p_i)\) is a function of the