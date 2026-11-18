# Table 1 Right-to-Left CSD conversion table.

| b_{i+1} | b_i | c_i | y_i | c_{i+1} |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 1 |

In the literature, some integer transforms have been used for data hiding [12-14]. The invertible integer transform which calculates the mean and difference values of the adjacent pixels exploits the correlations among adjacent pixels in an image region. In the sequel, we describe the invertible integer transform of 2×2, 3×3, 4×4 and 5×5 block size that we adopted for data hiding.

# (i) Invertible Integer Transform of 2×2 Block Size

In a grayscale image _I_, every 2×2 adjacent pixels are grouped into a quad denoted by \( f = \begin{bmatrix} p_0 & p_1 \\ p_2 & p_3 \end{bmatrix} \), where the gray values \( p_0, p_1, p_2, p_3 \in \mathbb{N} \) which is the set of integers.

The forward integer transform, \(\mathbf{T}(\cdot)\), is defined as

```
\( m = \left\lfloor \frac{p_0 + p_1 + p_2 + p_3}{4} \right\rfloor \)
\( d_1 = p_0 - p_1 \)
\( d_2 = p_0 - p_2 \)
\( d_3 = p_0 - p_3 \) (1)
```

The inverse integer transform \( \begin{bmatrix} p_0 & p_1 \\ p_2 & p_3 \end{bmatrix} = \mathbf{T}^{-1} \left( \begin{bmatrix} m & d_1 \\ d_2 & d_3 \end{bmatrix} \right) \) is given by