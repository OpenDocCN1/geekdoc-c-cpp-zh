![](bbox=[0.35, 0.08, 0.65, 0.21])

Fig. 2. The solution circle ($\Gamma_1$) created by the intersection of anchor nodes A and B

Using anchor nodes A and B and the data $\rho_1$ and $\rho_2$, the solution circle formula can be formulated:

```
$$\Gamma_1 = \left\{ (x, y) \left| (x - T_x)^2 + (y - T_y)^2 = \frac{(S_x - U_x)^2 + (S_y - U_y)^2}{4} \right. \right\}$$
```

where $S$ and $U$ represent points on the circumference of the circle that are collinear with A and B, and $T$ represents the center of the circle.

To solve the circle formula, $S, U,$ and $T$ must be identified. First, the coordinates of S are determined using the following formula:

```
$$\begin{aligned} S_x &= A_x + \frac{r_1}{r_1 + r_2}(B_x - A_x) = \frac{r_1 B_x + r_2 A_x}{r_1 + r_2} \\ S_y &= A_y + \frac{r_1}{r_1 + r_2}(B_y - A_y) = \frac{r_1 B_y + r_2 A_y}{r_1 + r_2} \end{aligned}$$
```

After having determined the coordinates of S, those of U can be obtained using similar formulae:

```
$$\begin{aligned} U_x &= A_x + \frac{r_1}{r_1 - r_2}(B_x - A_x) = \frac{r_1 B_x - r_2 A_x}{r_1 - r_2} \\ U_y &= A_y + \frac{r_1}{r_1 - r_2}(B_y - A_y) = \frac{r_1 B_y - r_2 A_y}{r_1 - r_2} \end{aligned}$$
```

When the coordinated of both S and U are known, these can be used to determine the coordinates of T:

```
$$\begin{aligned} T_x &= \frac{1}{2}(S_x + U_x) = \frac{r_1^2 B_x - r_2^2 A_x}{r_1^2 - r_2^2} \\ T_y &= \frac{1}{2}(S_y + U_y) = \frac{r_1^2 B_y - r_2^2 A_y}{r_1^2 - r_2^2} \end{aligned}$$
```

The solution circle $\Gamma_1$ is determined based on the ratio of $\rho_1$ to $\rho_2$; if $\rho_1$ and $\rho_2$ are identical, a circle cannot be formed and a straight line is formed instead (Fig. 3). If $\rho_1$ and $\rho_2$ are identical, the following formulaea must be used to calculate the formula of the straight line for subsequent use:

```
$$\begin{aligned} T_x &= \frac{1}{2}(A_x + B_x) \\ T_y &= \frac{1}{2}(A_x + B_x) \end{aligned}$$
```