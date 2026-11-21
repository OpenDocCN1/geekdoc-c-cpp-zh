with

$t_n^j = t_n + \gamma^j \Delta t, \quad 0 < \gamma^j < 1, \quad \sum_{j=1}^J \alpha_{j,k} = \gamma^k.$

We thus obtain the family of *Runge-Kutta schemes*. The values of the coefficients are tabulated. These methods remain explicit, but the step $t_{n+1}$ is achieved in several stages.

# 1.2.5. Leslie's equation (Perron–Frobenius theorem, power method)

We consider here a population dynamics problem. We divide the population into $n$ age classes. At instant $t \ge 0$, $x_j(t)$ is the number of individuals in the $j^{\text{th}}$ class. Its dynamics depends

+   - on the fertility rates of the age classes: $f_j > 0$ is the average rate of newborns—that is to say, individuals within class $1$—produced by individuals in the class $j$;

+   - on the transition rate $0 \le t_{j+1,j} < 1$, which gives the proportion of individuals in the age category $j$ that can reach the age category $j+1$.

The population's behavior is completely described by the Leslie matrix

![](bbox=[0.15, 0.53, 0.65, 0.73])

We will analyze how the asymptotic behavior of the population for large times is related to the remarkable spectral properties of the matrix $L$. For more details about Leslie's model, we refer the reader to [CUS 98] and the original articles [LES 45, LES 48].