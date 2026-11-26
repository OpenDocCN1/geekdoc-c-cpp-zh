Given the relation (12.15), it is straightforward to compute the expected value of the squared position at a given large time. We have:

\(\langle x^2(t) \rangle \sim a^2 \frac{t}{D}\).

Just like $x^2$, the dimensions of the factor $a^2$ are of a squared length.

# Hands on 12.2 - Two-dimensional random walks

![](bbox=[0.09, 0.31, 0.16, 0.35])

Analyze various two-dimensional random walks numerically. First average out the results, and then analyze the corresponding probability distribution. Save $x_1(t)$ and $x_2(t)$ at several chosen time instances (for instance $t = 10, 100, 1000$ and $10000$). Reconstruct $P_t(x_1)$ and find out its functional form. Is it a Gaussian distribution? Verify that for larger times the distribution resembles more and more a Gaussian distribution by comparing it to the expression we have derived in (12.15). Note that in case you consider only one component, the expression needs to be modified accordingly. Use programs allowing us to determine the best interpolation. (For example `gnuplot` allows us to perform a *best fit* with respect to some user-defined function). Also compute the first moments of these distributions from the numerical data. Compare them to those of a Gaussian distribution.

![](bbox=[0.28, 0.6, 0.72, 0.82])

Fig. 12.7 $x_2(t)$ as a function of $x_1(t)$ for a generic two-dimensional random walk trajectory. A million steps of the walker are plotted.