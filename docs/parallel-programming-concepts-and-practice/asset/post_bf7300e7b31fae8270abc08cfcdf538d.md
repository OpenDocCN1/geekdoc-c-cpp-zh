
![](img/060e94bd0995d0022741c9074160fafb_11_0.png)

**FIGURE 1.1** Summation of n = 1024 numbers on p = 2 PEs: (A) initially PE #0 stores the whole input data locally; (B) PE #0 sends half of the input to PE #1 (takes time 3); (C) Each PE sums up its 512 numbers (takes time 511); (D) PE #1 sends its partial sum back to PE #0 (takes time 3); (E) to finalize the computation, PE #0 adds the two partial sums (takes time 1). Thus, the total runtime is T(2, 1024) = 3 + 511 + 3 + 1 = 518.

Subsequently, PE #0, PE #1, PE #2, and PE #3 add their respective partial sums (takes time 1). PE #2 and PE #3 then send their partial sums to PE #0 and PE #1, respectively (takes time 3). PE #0 and PE #1 add their respective partial sums (takes time 1). PE #1 then sends its partial sum to PE #0 (takes time 3). Finally, PE #0 adds the two partial sums (takes time 1). The overall required runtime is T(8, n) = 3 + 3 + 3 + n / 8 − 1 + 3 + 1 + 3 + 1. The computation for n = 1024 = 2^10 thus has a runtime of T(8, 1024) = 3 + 3 + 3 + 127 + 1 + 3 + 1 + 3 + 1 + 1 = 148. The speedup for this case is T(1, 1024) / T(8, 1024) = 1023 / 148 = 6.91 resulting in an efficiency of 86%. The decreasing efficiency is again caused by the additional communication overhead required for the larger number of processors.

We are now able to analyze the runtime of our parallel summation algorithm in a more general way using p = 2^q PEs and n = 2^k input numbers:

- Data distribution time: 3 x q.
- Computing local sums: n/p - 1 = 2^{k-q} - 1.
- Collecting partial results: 3 x q.
- Adding partial results: q.

![](img/060e94bd0995d0022741c9074160fafb_12_0.png)

**FIGURE 1.2**
Summation of \(n = 1024\) numbers on \(p = 4\) PEs: (A) initially PE #0 stores the whole input in its local memory; (B) PE #0 sends half of its input to PE #1 (takes time 3); (C) PE #0 and PE #1 send half of their data to PE #2 and PE #3 (takes time 3); (D) Each PE adds its 256 numbers (takes time 255); (E) PE #2 and PE #3 send their partial sums to PE #0 and PE #1, respectively (takes time 3). Subsequently, PE #0 and PE #1 add their respective partial sums (takes time 1); (F) PE #1 sends its partial sum to PE #0 (takes time 3), which then finalizes the computation by adding them (takes time 1). Thus, the total runtime is \(T(4, 1024) = 3 + 3 + 255 + 3 + 1 + 3 + 1 = 269\).

![](img/060e94bd0995d0022741c9074160fafb_13_0.png)

FIGURE 1.3 The initial data distribution steps for n = 1024 and p = 8: (A) Initially PE #0 stores the whole input in its local memory and sends half of its input to PE #1; (B) PE #0 and PE #1 send half of their (remaining) data to PE #2 and PE #3; (C) PE #0, PE #1, PE #2, and PE #3 each send half of their (remaining) input data to PE #4, PE #5, PE #6, and PE #7.

Thus, we get the following formula for the runtime:

```
T(p, n) = T(2^q, 2^k) = 3q + 2^{k-q} - 1 + 3q + q = 2^{k-q} - 1 + 7q. (1.4)
```

Fig. 1.4 shows the runtime, speedup, cost, and efficiency of our parallel algorithm for n = 1024 and p ranging from 1 to 512. This type of runtime analysis (where the input size is kept constant and the number of PEs is scaled) is called strong scalability analysis. We can see that the efficiency

![](img/060e94bd0995d0022741c9074160fafb_14_0.png)

FIGURE 1.4
Strong scalability analysis: runtime, speedup, cost, and efficiency of our parallel summation algorithm for adding n = 1024 numbers on a varying number of PEs (ranging from 1 to 512).

is high for a small number of PEs (i.e. p << n), but is low for a large number of PEs (i.e. p ≈ n). This behavior can also be deduced from Eq. (1.4): for the case p << n, holds 2^(k-q) >> 7q (i.e., the term for computation dominates), while it holds 2^(k-q) << 7q for the case p ≈ n (i.e., the term for communication time dominates). Thus, we can conclude that our algorithm is not strongly scalable.

Now, we want to change our analysis a bit by not only increasing the number of PEs but additionally increasing the input data size at the same time. This is known as weak scalability analysis. Fig. 1.5 shows the speedup and efficiency of our algorithm for n ranging from 1024 to 524,288 and p ranging from 1 to 512. We can see that the efficiency is kept high (close to 100%) even for a large number of PEs. This behavior can again be deduced from Eq. (1.4): since both n and p are scaled at the same rate, the term relating to the computation time is constant for varying number of PEs (i.e. 2^(k-q) = 1024 in Fig. 1.5), while the term for the communication (7q = 7 x log(p)) only grows at a logarithmic rate. Thus, we can conclude that our algorithm is weakly scalable.

The terms weak and strong scalability are also related to two well-known laws in parallel computing: Amdahl’s law and Gustafsson’s law, which we will discuss in more detail in Chapter 2.

![](img/060e94bd0995d0022741c9074160fafb_15_0.png)

FIGURE 1.5 Weak scalability analysis: speedup and efficiency of our parallel summation algorithm for adding \( n = 1024 \times p \) numbers on \( p \) PEs (\( p \) ranging from 1 to 512).

## THE GENERAL CASE AND THE COMPUTATION-TO-COMMUNICATION RATIO

In general, let \( \alpha > 0 \) be the time needed to perform a single addition and \( \beta > 0 \) be the time to communicate a stack of numbers. Note that we have previously chosen \( \alpha = 1 \) and \( \beta = 3 \). Then the general formula for the runtime is given by

```
\( T_{\alpha, \beta}(2^q, 2^k) = \beta q + \alpha(2^{k-q} - 1) + \beta q + \alpha q = 2\beta q + \alpha(2^{k-q} - 1 + q) \quad . \quad (1.5) \)
```

The speedup is defined as quotient of the sequential and the parallel runtime:

```
\( S_{\alpha, \beta}(2^q, 2^k) = \frac{T_{\alpha, \beta}(2^0, 2^k)}{T_{\alpha, \beta}(2^q, 2^k)} = \frac{\alpha(2^k - 1)}{2\beta q + \alpha(2^{k-q} - 1 + q)} \quad . \quad (1.6) \)
```

For our example we define the *computation-to-communication ratio* as \( \gamma = \frac{\alpha}{\beta} \). The speedup then tends to zero if we compute the limit \( \gamma \to 0 \) for \( q > 0 \):

```
\( S_{\gamma}(2^q, 2^k) = \frac{\gamma(2^k - 1)}{2q + \gamma(2^{k-q} - 1 + q)} \text{ and } \lim_{\gamma \to 0} S_{\gamma}(2^q, 2^k) = 0 \quad . \quad (1.7) \)
```

The first derivative of \( S_{\gamma}(2^q, 2^k) \) with respect to \( \gamma \) for fixed \( q \) and \( k \) is always positive, i.e. the speedup is monotonically decreasing if we increase the communication time (reduce the value of \( \gamma \)). Let \( k > q > 0 \), \( A(k) = 2^k - 1 > 0 \), and \( B(q, k) = 2^{k-q} - 1 + q > 0 \); then we can simply apply the quotient rule:

```
\( \frac{d}{d\gamma} S_{\gamma}(2^q, 2^k) = \frac{d}{d\gamma} \frac{\gamma A(k)}{2q + \gamma B(q, k)} = \frac{2q A(k)}{(2q + \gamma B(q, k))^2} > 0 \quad . \quad (1.8) \)
```

As a result, decreasing the computation-to-communication ratio is decreasing the speedup independent of the number of used compute units \( p = 2^q > 1 \) - an observation that is true for the majority of parallel algorithms. The speedup \( S_{\gamma}(2^q, 2^k) \) interpreted as function of \( q \) exhibits a local maximum at

![](img/060e94bd0995d0022741c9074160fafb_16_0.png)

**FIGURE 1.6**
Functional dependency \( F(\gamma, q) = S_\gamma(p, n) \) of the speedup for a varying number of compute units \( p = 2^q \), varying computation-to-communication ratios \( \gamma \), and a fixed amount \( n = 2^{10} \) of processed numbers (strong scaling). The thick line represents the points of optimal speedups \( S_\gamma(p(\gamma), n) \) where \( p(\gamma) = \frac{\gamma \ln 2}{\gamma + \ln 2} n \).

\( p = \frac{\gamma \ln 2}{\gamma + \ln 2} n \) since

```
\(\frac{\mathrm{d}}{\mathrm{d}q} S_\gamma \left( 2^q, 2^k \right) = \frac{\mathrm{d}}{\mathrm{d}q} \frac{\gamma A(k)}{2q + \gamma \left( 2^{k-q} - 1 + q \right)}\)
\( = \frac{\gamma A(k) \left( 2 - \gamma 2^{k-q} \ln 2 + \gamma \right)}{\left( 2q + \gamma \left( 2^{k-q} - 1 + q \right) \right)^2} \stackrel{!}{=} 0\)
(1.9)
```

and thus \( 2 + \gamma - \gamma 2^{k-q} \ln 2 \Leftrightarrow 0 \Leftrightarrow 2^q = \frac{\gamma \ln 2}{2 + \gamma} 2^k \).

For \( \gamma = \frac{1}{3} \) and \( n = 1024 \), as in our toy model, we obtain roughly \( p \approx 100 \) compute units for an optimal speedup. Furthermore, we observe that the longer the communication takes the less compute units should be used. The functional dependency for the speedup \( F(\gamma, q) := S_\gamma(2^q, 2^{10}) \) for a fixed amount of \( n = 2^{10} = 1024 \) numbers is plotted in Fig. 1.6.

Concluding, let us derive some take-home-messages from what we have seen in our general analysis:

- 1. Speedup depends on both the number of employed compute units and the computation-to-communication ratio for a fixed amount of numbers.
- Speedup usually increases the more compute units are employed up to a local maximum. However, it will decrease if we use too many units.
