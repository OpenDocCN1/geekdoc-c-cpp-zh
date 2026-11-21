Before these multinomial probabilities can be evaluated in PROC MI, values of the parameters Σ*, μ*g, and q*g must be drawn from the appropriate distributions. The sequence of three “draws” begins withΣ*, the simulated posterior value of the common MVN variance covariance matrix, Σ. Through the PCOV= option, PROC MI provides two options. The default (also PCOV=POSTERIOR) is to draw the value of Σ* from its posterior distribution, which under the PROC MI assumption of a noninformative prior is the inverted Wishart distribution:

```
p(Σ | X) ~ W^-1 (n - G,(n - G)S),
where :
n = total sample size;
G = total number of groups in nominal classification variable Y;
and
S = the fixed estimate of the pooled covariance matrix for the observed Xs,
= 1/(n - 1) Σ (n_g - 1)S_g
```

The option, PCOV=FIXED, specifies that the Σ* is simply set to the fixed value of S estimated from the observed X values.

The second step is to draw the values of the group-specific mean vectors from their respective posterior distributions. PROC MI assumes a noninformative prior for the values of these group mean vectors. The posterior distribution for each group mean is therefore the normal distribution:

```
p(μ_g | Σ, x̄_g) ~ N[x̄_g, (1 / n_g) Σ_g]
```

Note that these draws condition on the previously drawn value for Σ*.

Next, PROC MI computes or draws the q values of the prior probabilities of belonging to group g=1,...,G. The PRIOR= option allows the user to