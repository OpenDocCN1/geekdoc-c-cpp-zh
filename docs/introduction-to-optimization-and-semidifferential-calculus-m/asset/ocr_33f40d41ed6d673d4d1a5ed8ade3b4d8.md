# Exercise 7.4

Given an integer \( n \ge 1 \), define the function \( f : \mathbb{R}^n \to \mathbb{R} \):

\( f(x) \stackrel{\text{def}}{=} \sum_{i=1}^n |x_i|. \) (2.4)

+   (i) Prove that the function \( f \) is convex and Lipschitzian on \( \mathbb{R}^n \) and give the expression of its semidifferential \( df(x; v) \).

+   (ii) For \( n = 2 \), compute \( df(x; v) \) at points \( x = (1, 1), (0, 1), (1, 0), (0, 0) \) as a function of \( v = (v_1, v_2) \). In which cases is \( f \) Gateaux differentiable?

Answer: (i) The function \( f \) is the sum of \( n \) functions \( f_i(x) = |x_i| \). Therefore, it is sufficient to prove that each function \( f_i \) is convex and Lipschitzian on \( \mathbb{R}^n \) and that its semidifferential exists since the finite sum preserves the three properties. For the absolute value,

\( ||y_1| - |x_1|| \le |y_1 - x_1| \le \left\{ \sum_{i=1}^n |y_i - x_i|^2 \right\}^{1/2} = \|y - x\| \)

and \( f_i \) is Lipschitzian on \( \mathbb{R}^n \); for all \( \lambda \in [0, 1] \) and \( x, y \in \mathbb{R}^n \),

\( |(\lambda x + (1 - \lambda)y)_i| \le |\lambda x_i| + |(1 - \lambda)y_i| = \lambda |x_i| + (1 - \lambda)|y_i| \)

and \( f_i \) is convex. For the semidifferential, consider the differential quotient with \( t > 0 \), \( x \) and \( v \):

\( \frac{|x_i + tv_i| - |x_i|}{t} \to \begin{cases} \frac{x_i}{|x_i|} v_i, & \text{if } x_i \neq 0 \\ |v_i|, & \text{if } x_i = 0 \end{cases} \)
\( \Rightarrow df(x; v) = \sum_{i=1}^n \begin{cases} \frac{x_i}{|x_i|} v_i, & \text{if } x_i \neq 0 \\ |v_i|, & \text{if } x_i = 0. \end{cases} \)

+   (ii) For \( n = 2 \),

\( df(x; v) = \begin{cases} \frac{x_1}{|x_1|} v_1, & \text{if } x_1 \neq 0 \\ |v_1|, & \text{if } x_1 = 0 \end{cases} + \begin{cases} \frac{x_2}{|x_2|} v_2, & \text{if } x_2 \neq 0 \\ |v_2|, & \text{if } x_2 = 0. \end{cases} \)

In particular,

\( df((1, 1); (v_1, v_2)) = v_1 + v_2. \)
\( df((0, 1); (v_1, v_2)) = |v_1| + v_2. \)
\( df((1, 0); (v_1, v_2)) = v_1 + |v_2|. \)
\( df((0, 0); (v_1, v_2)) = |v_1| + |v_2|. \)

+   (iii) From part (i), \( f \) is Gateaux differentiable at \( x = (x_1, ..., x_n) \) if and only if \( x_i \neq 0 \) for all \( i \).