\(\Pr(Y_{S-1} \ge \frac{c}{\epsilon^2}) \le \frac{E[Y_{S-1}]}{c/\epsilon^2} \le \frac{\epsilon^2}{c} \frac{Q}{2^{S-1}}\)
\(\le \frac{2\epsilon^2}{c} \frac{24}{\epsilon^2}\)
\(\text{since } \frac{Q}{2^S} < \frac{24}{\epsilon^2}\)

Therefore, combining these 2 bounds we have :

\(\Pr(\text{FAIL}) \le \frac{2^S}{\epsilon^2 Q} + 2 \frac{\epsilon^2}{c} \frac{24}{\epsilon^2}\)
\(\le \frac{1}{\epsilon^2} \frac{\epsilon^2}{12} + \frac{48}{c} = \frac{1}{12} + \frac{48}{c} \le \frac{1}{6}\)
\(\text{for } c \ge 12 \cdot 48.\)

Now use the median of \(O(\log(1/\delta))\) independent trials to boost the success prob. to \(\ge 1 - \delta\).