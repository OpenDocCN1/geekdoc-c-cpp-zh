![](bbox=[0.26, 0.105, 0.735, 0.385])

**FIGURE 1.6**
Functional dependency \( F(\gamma, q) = S_y(p, n) \) of the speedup for a varying number of compute units \( p = 2^q \), varying computation-to-communication ratios \( \gamma \), and a fixed amount \( n = 2^{10} \) of processed numbers (strong scaling). The thick line represents the points of optimal speedups \( S_y(p(\gamma), n) \) where \( p(\gamma) = \frac{\gamma \ln 2}{\gamma + \ln 2} n \).

\( p = \frac{\gamma \ln 2}{\gamma + \ln 2} n \) since

```
\(\frac{\mathrm{d}}{\mathrm{d}q} S_y \left( 2^q, 2^k \right) = \frac{\mathrm{d}}{\mathrm{d}q} \frac{\gamma A(k)}{2q + \gamma \left( 2^{k-q} - 1 + q \right)}\)
\( = \frac{\gamma A(k) \left( 2 - \gamma 2^{k-q} \ln 2 + \gamma \right)}{\left( 2q + \gamma \left( 2^{k-q} - 1 + q \right) \right)^2} \stackrel{!}{=} 0\)
(1.9)
```

and thus \( 2 + \gamma - \gamma 2^{k-q} \ln 2 \Leftrightarrow 0 \Leftrightarrow 2^q = \frac{\gamma \ln 2}{2 + \gamma} 2^k \).

For \( \gamma = \frac{1}{3} \) and \( n = 1024 \), as in our toy model, we obtain roughly \( p \approx 100 \) compute units for an optimal speedup. Furthermore, we observe that the longer the communication takes the less compute units should be used. The functional dependency for the speedup \( F(\gamma, q) := S_y(2^q, 2^{10}) \) for a fixed amount of \( n = 2^{10} = 1024 \) numbers is plotted in Fig. 1.6.

Concluding, let us derive some take-home-messages from what we have seen in our general analysis:

+   1. Speedup depends on both the number of employed compute units and the computation-to-communication ratio for a fixed amount of numbers.

+   • Speedup usually increases the more compute units are employed up to a local maximum. However, it will decrease if we use too many units.