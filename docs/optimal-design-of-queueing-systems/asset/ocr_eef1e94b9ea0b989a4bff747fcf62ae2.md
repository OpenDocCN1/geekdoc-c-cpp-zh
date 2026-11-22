times have a hyper-exponential distribution with first and second moments

```
\(\mathbb{E}[\boldsymbol{S}] = \sum_{k \in M} \frac{\lambda_k}{\mu_k},\)
\(\mathbb{E}[\boldsymbol{S}^2] = \sum_{k \in M} \frac{2\lambda_k}{\mu_k^2},\)
```

respectively.

When class \(i\) is dominant with arrival rate \(\lambda\), the system operates as a single-class \(M/M/1\) queue with arrival rate \(\lambda\) and service rate \(\mu_i\) (the \(i\)-system). Let \(\mathcal{U}_i(\lambda)\) denote the net utility function for this system. Then

```
\(\mathcal{U}_i(\lambda) = r_i \lambda - \frac{h_i \lambda}{\mu_i - \lambda}.\)
```

Recall that, under both individual and social optimization, class \(i\) will have a positive arrival rate if and only if \(r_i > h_i / \mu\), or, equivalently,

```
\(\frac{r_i}{h_i} > \frac{1}{\mu_i} \quad (4.84)\)
```

So without loss of generality we assume that (4.84) holds for all \(i \in M\).

The individually optimal single-class allocation for class \(i\) is

```
\(\chi_i^i = \mu_i - \frac{h_i}{r_i}.\)
```

For the case of zero tolls, it follows from the results in Section 4.5.5 that class \(i\) dominates class \(k\) under individual optimality if and only if

```
\(\frac{r_i}{h_i} - 1/\mu_i \ge \frac{r_k}{h_k} - 1/\mu_k \quad (4.85)\)
```

Now consider the single-class allocation under social optimality. This is found by comparing the objective-function values for social optimization under the various single-class allocations. The socially optimal single-class allocation for class \(i\) is

```
\(\lambda_i^* = \mu_i - \sqrt{\frac{\mu_i h_i}{r_i}}.\)
```

Substituting \(\lambda = \lambda_i^*\) into the above expression for \(\mathcal{U}_i(\lambda)\) yields

```
\(\begin{aligned}
\mathcal{U}_t(\lambda_i^*) &= r_i \mu_i - \sqrt{\mu_i h_i r_i} - \frac{h_i \left( \mu_i - \sqrt{\frac{\mu_i h_i}{r_i}} \right)}{\sqrt{\frac{\mu_i h_i}{r_i}}} \n&= r_i \mu_i - 2 \sqrt{\mu_i h_i r_i} - h_i \n&= \mu \left( r_i - 2 \sqrt{\frac{h_i r_i}{\mu}} - \frac{h_i}{\mu} \right) \n&= \left( \sqrt{\mu_i r_i} - \sqrt{h_i} \right)^2 .
\end{aligned}\)
```