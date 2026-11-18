\(p_0 = m + \left\lceil \frac{d_1 + d_2 + d_3}{4} \right\rceil\)
\(p_1 = p_0 - d_1\)
\(p_2 = p_0 - d_2\)
\(p_3 = p_0 - d_3\)
(2)

where \(\lceil \cdot \rceil\) denotes the mathematical ceil operation.

# (ii) Invertible Integer Transform of 3×3 Block Size

In a grayscale image \(I\), every 3×3 adjacent pixels are grouped together and denoted by \(f = \begin{bmatrix} p_0 & p_1 & p_2 \\ p_3 & p_4 & p_5 \\ p_6 & p_7 & p_8 \end{bmatrix}\), where \(p_i, i = 0, 1, \dots, 8 \in \mathbb{N}\).

The forward integer transform, \(T(\cdot)\), is defined as

\(m = \left\lceil \frac{\sum_{i=0}^8 p_i}{9} \right\rceil\)
(3)

\(d_i = p_4 - p_i\), where \(i = 0, 1, 2, \dots, 8\) and \(i \neq 4\)

where \(m\) denotes the mean value; \(d_i\) denotes the difference value between \(p_4\) and \(p_1, p_2, p_3, p_5, p_6, p_7, p_8\). The inverse integer transform is given by

\(\begin{bmatrix} p_0 & p_1 & p_2 \\ p_3 & p_4 & p_5 \\ p_6 & p_7 & p_8 \end{bmatrix} = T^{-1} \left( \begin{bmatrix} d_0 & d_1 & d_2 \\ d_3 & m & d_4 \\ d_5 & d_6 & d_7 \\ d_8 \end{bmatrix} \right)\)

\(p_4 = m + \left\lceil \frac{\sum_{i=0, i \neq 4}^8 p_i}{9} \right\rceil\)
(4)

\(p_i = p_4 - d_i\), where \(i = 0, 1, 2, \dots, 8\) and \(i \neq 4\)

# (iii) Invertible Integer Transform of 4×4 Block Size

In a grayscale image \(I\), every 4×4 adjacent pixels are grouped together and denoted by \(f = \begin{bmatrix} p_0 & p_1 & p_2 & p_3 \\ p_4 & p_5 & p_6 & p_7 \\ p_8 & p_9 & p_{10} & p_{11} \\ p_{12} & p_{13} & p_{14} & p_{15} \end{bmatrix}\), where \(p_i, i = 0, 1, \dots, 15 \in \mathbb{N}\).