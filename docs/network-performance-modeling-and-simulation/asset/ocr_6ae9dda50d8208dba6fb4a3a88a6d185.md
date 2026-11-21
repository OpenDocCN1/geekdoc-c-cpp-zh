that here we also keep track of the changes in the directing Markov process.

Defining \( G(z, s) := \int_{y=0}^{\infty} \sum_{x=0}^{\infty} \int_{v=0}^{\infty} e^{-xs} dG_x(y, z) s^y dH(y) \), which describes the number of customers served during a busy period and the length of that busy period, it can be shown that this function satisfies the following functional equation

```
\( G(z, s) = z \int_{x=0}^{\infty} e^{-xs} e^{D[G(z,s)]x} dH(x), \text{for } |z| \le 1, Re \ s \ge 0, \quad (3) \)
```

with \( D[G(z, s)] := \sum_{k=0}^{\infty} D_k (G(z, s))^k \).

Notice that expression (3) can be seen as the matrix equivalent of the busy period equation for the ordinary M/G/1 queue: \( G(z, s) = z h(s + \lambda - \lambda G(z, s)) \) (cf. Takács[19] p.32).

The matrix \( G(z, s) \) and the derived matrices \( G(s) := G(1, s) \) and \( G := G(0) \) are key elements in the analysis of the stationary performance measures of the \( BMAP/G/1 \); the busy period is related to first-passage times and recurrence times. An important vector is \( g \) which satisfies \( gG = g \) and \( ge = 1 \). \( g \) can be interpreted as the vector of stationary probabilities \( \lim_{t \to \infty} (\Pr\{J(t) = j | \text{server idle}\}) \). The mean arrival rate of the \( BMAP/G/1 \) queue is \( \lambda' = \lambda D'(1)e \), the load \( \rho \) is given by \( \lambda'h_1 \).

# The virtual waiting time

Define the vector random variable \( \mathbf{V} \) with distribution function \( V(\cdot) \)

```
\( V_x(x) := \Pr\{ \text{At an arbitrary time the amount of work in the system is at most } x \text{ and the directing Markov process is in state } j \}.\)
```

Let \( v(s) \) denote the LST of \( V(\cdot) \), then \( v(s) \) satisfies

```
\( v(s) = s(1 - \rho)[syI + D(h(s))]^{-1}, Re \ s \ge 0, \quad (4) \)
\( v(0) = \pi. \)
```

Again, notice the similarity between expression (4) and the LST \( \hat{v}(s) \) of the virtual waiting time in the ordinary M/G/1 queue, which is

```
\( \hat{v}(s) = \frac{s(1 - \rho)}{s - \lambda(1 - \hat{h}(s))}. \quad (5) \)
```

The LST \( w(s) \) of the waiting time distribution of an arbitrary batch customer can be obtained from (4) by conditioning on the state of