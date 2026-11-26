where \(\beta^W\) is the precision of an observation (we can make this dependent on \(x\) if necessary). For all \(x \neq x^n\), \(\pi_x^n\) and \(\beta_x^n\) remain unchanged. The transition function, which we earlier wrote as a generic function

\(S^{n+1} = S^M(S^n, x^n, W^{n+1})\)

in Equation (1.16), is given by Equations (4.1) - (4.2).

# 4.2.5 Objective function

Each time we prescribe a drug \(x = x^n\), we observe the reduction in the A1C represented by \(W_{x^n}^{n+1}\). We want to find a policy that chooses a drug \(x^n = X^\pi(S^n)\) that maximizes the expected total reduction in A1C. Our canonical model used \(C(S^n, x^n, W^{n+1})\) as our performance metric. For this problem, this would be

```
\(C(S^n, x^n, W^{n+1}) = W_{x^n}^{n+1}\).
```

We write the problem of finding the best policy as

```
\(\max_x \mathbb{E} \left\{ \sum_{n=0}^{N-1} W_{x^n}^{n+1} | S_0 \right\}, \quad (4.3)\)
```

where \(x^n = X^\pi(S^n)\), and \(S^{n+1} = S^M(S^n, x^n, W^{n+1})\). Here, the conditioning on \(S_0\) is particularly important because it carries the prior distribution of belief.

# 4.3 Modeling uncertainty

Sampling random outcomes for our asset selling problem was relatively simple. For our medical setting, generating outcomes of the random variables \(W^1, \dots, W^n, \dots\) is a bit more involved.

With the asset selling problem, we were generating random variables with mean 0 and a given variance which we assumed was known. In this medical application, the reduction in the A1C from a particular drug is a noisy observation of the true mean \(\mu_x\) (for a particular patient) which we can write as

```
\(W^{n+1} = \mu_x + \varepsilon^{n+1},\)
```