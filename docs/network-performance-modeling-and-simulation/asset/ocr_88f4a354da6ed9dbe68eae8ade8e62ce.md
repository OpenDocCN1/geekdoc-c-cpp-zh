the directing Markov process given that an arrival takes place. Let \(q_i = (\sum_{k=1}^\infty D_k e_i)/\lambda_i\) denote the probability that a transition from \(i\) generates a batch arrival, then

```
\(w(s) = \frac{v(s)q}{\pi q}, \quad Res \ge 0.\) (6)
```

For our numerical experiments we calculated the mean virtual waiting time from

```
\(\text{EV} = (\text{EV})e\pi + \pi - ((1 - \lambda'h_1)g + h_1\pi D'(1))[e\pi + D]^{-1},\) (7)
```

in which \((\text{EV})e\) is given by

```
\((\text{EV})e = \frac{1}{2(1-\rho)} \left[ 2\rho - ((1-\rho)g + \pi h_1 D'(1)) [e\pi + D]^{-1} h_1 D'(1)e \right. \\
\left. + \pi (h_1^2 D'(1) + h_2 D'(1)e) \right].\) (8)
```

# Remark on numerical implications

The equations for the moments of performance measures look complicated; they involve inverses of matrices (e.g. \([e\pi + D]^{-1}\)) and solutions of functional equations and linear sets of equations (cf. (3), or \(gG = g\)). In practice, however, the numerical evaluations can be done quite efficiently. For example, when the LST of the service time distribution is explicitly known, the solution of (3) reduces to an iterative procedure only involving elementary arithmetic operations.