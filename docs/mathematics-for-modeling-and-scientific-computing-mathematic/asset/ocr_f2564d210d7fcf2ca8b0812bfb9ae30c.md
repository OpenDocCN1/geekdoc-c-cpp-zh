![](bbox=[0.28, 0.11, 0.72, 0.54])

Figure 2.8. Example of an non admissible grid: the segment $G_i G_j$ does not intersect the edge common to $T_i$ and $T_j$, at a right angle; the numerical unknowns contained in $G_i$ and $G_i$ are not enough to derive a discrete derivative in the direction of the normal vector $n(y_*)$

LEMMA 2.5.— The set $V_h$ is a vector space of dimension $I$ spanned by the functions

\(x \mapsto \varphi_j(x) = \left\{ \begin{array}{ll} \frac{x - x_{j-1}}{x_j - x_{j-1}} & \text{for } x_{j-1} \le x \le x_j, \\ \frac{x_{j+1} - x}{x_{j+1} - x_j} & \text{for } x_j \le x \le x_{j+1}, \\ 0 & \text{elsewhere} \end{array} \right.\)

with \(j \in \{1, ..., I\}\).