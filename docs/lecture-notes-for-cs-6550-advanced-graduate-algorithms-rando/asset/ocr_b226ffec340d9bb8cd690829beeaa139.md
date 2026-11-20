\(\le \frac{\text{Var}[Y]}{(\epsilon F_k)^2} = \frac{1}{3}\)

So with probability at least 2/3, Y is an \(\epsilon\)-approximation of \(F_k\). How can we boost this probability to at least \(1 - \delta\)? We repeat the above procedure \(T\) times and take the median of the \(T\) estimates. Suppose we do this \(T = c \log(1/\delta)\) times and get estimates \(Y_1, ..., Y_T\). Then, consider the indicator random variable for \(Y_j\) being an \(\epsilon\)-approximation

\(Z_j = \begin{cases} 1 & |Y_j - F_k| \le \epsilon F_k \\ 0 & \text{otherwise} \end{cases}\)

Then, for \(Z = \sum_j Z_j\), we have \(\text{E}[Z] \ge \frac{2}{3}t\). Note that if \(Z \ge \frac{t}{2}\), the median of \(Y_1, ..., Y_T\) must be an \(\epsilon\)-approximation. We now analyze the probability of this event

\(\text{Pr}[Z < \frac{t}{2}] \le \text{Pr}[Z \le \text{E}[Z](1 - \frac{1}{6})] \le e^{-\frac{1}{2} \frac{1}{3^2} \frac{2}{3}t} = e^{-\frac{t}{27}} \le \delta\)

where the last inequality holds for \(c \ge 6^2 3^2\).

# ## References

+   [1] Noga Alon, Yossi Matias, and Mario Szegedy. The space complexity of approximating the frequency moments. J. Comput. Syst. Sci., 58(1):137147, 1999.