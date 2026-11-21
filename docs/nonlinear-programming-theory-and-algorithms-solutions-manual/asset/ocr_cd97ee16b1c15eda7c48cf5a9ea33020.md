$x_1 x_2 x_3 \ge 15$ 
$(x_1, x_2, x_3) > 0$.

Letting $x_0 \equiv x_1^2 + x_2^2$, this problem can be equivalently posed (see Exercise 11.47) as the following posynomial geometric program (GP):

**GP:** Minimize $2x_0^{1/2} + 6x_1 + 6x_2 + 4x_3$ 
subject to 
$15x_1^{-1}x_2^{-1}x_3^{-1} \le 1$ 
$x_0^{-1}x_1^2 + x_0^{-1}x_2^2 \le 1$ 
$(x_0, x_1, x_2, x_3) > 0$.

For Problem GP, we have $M=7, n=4, DD=M-n-1=2, m=2, J_0=\{1, 2, 3, 4\}, J_1=\{5\}, J_2=\{6, 7\}$, with $\alpha_1=2, \alpha_2=6, \alpha_3=6, \alpha_4=4, \alpha_5=15, \alpha_6=1, \alpha_7=1$, and with

$a_1 = \begin{bmatrix} 1/2 \\ 0 \\ 0 \\ 0 \end{bmatrix}, a_2 = \begin{bmatrix} 0 \\ 1 \\ 0 \\ 0 \end{bmatrix}, a_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \\ 0 \end{bmatrix}, a_4 = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 1 \end{bmatrix}, a_5 = \begin{bmatrix} 0 \\ 0 \\ -1 \\ -1 \end{bmatrix}$. 
$a_6 = \begin{bmatrix} -1 \\ 2 \\ 0 \\ 0 \end{bmatrix}$ and $a_p = \begin{bmatrix} -1 \\ 0 \\ 2 \\ 0 \end{bmatrix}$.

Hence, the dual geometric program is given as follows:

**DGP:** Maximize $\sum_{k=1}^7 \delta_k \ln(\frac{\alpha_k}{\delta_k}) + u_1 \ln(u_1) + u_2 \ln(u_2)$ 
subject to 
$\frac{1}{2}\delta_1 - \delta_6 - \delta_7 = 0$ 
$\delta_2 - \delta_6 + 2\delta_6 = 0$ 
$\delta_3 - \delta_5 + 2\delta_7 = 0$ 
$\delta_4 - \delta_5 = 0$ 
$\delta_1 + \delta_2 + \delta_3 + \delta_4 = 1$ 
$u_1 = \delta_5$