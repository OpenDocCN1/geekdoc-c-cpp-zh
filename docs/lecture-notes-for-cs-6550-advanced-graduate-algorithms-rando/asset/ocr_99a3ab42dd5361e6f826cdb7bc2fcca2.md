# Averaging "Appropriately"

+   Group entries of the sketch into \( a = O(\log \delta^{-1}) \) groups of \( b = 12\epsilon^{-2} \)

+   Let \( Y_1, Y_2, \dots, Y_a \) be the average of squared entries in each group.

\(\mathbb{E}[Y_i] = F_2\)
\(\mathbb{V}[Y_i] \le 4F_2^2 / b\)

+   By Chebychev, \(\mathbb{P}[|Y_i - F_2| \ge \epsilon F_2] \le \frac{4F_2^2}{b(\epsilon F_2)^2} = 1/3\)

+   By Chernoff, \(\text{median}(Y_1, \dots, Y_a)\) is a \((\epsilon, \delta)\) approximation of \(F_2\).