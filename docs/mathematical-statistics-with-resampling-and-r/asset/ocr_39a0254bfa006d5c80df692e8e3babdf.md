from. Recall that the definition of bias is

```
bias = E[θ̂] - θ = E_F[θ̂] - θ_F,
```

the expected value of a statistic when sampling from a population F minus the corresponding parameter for that population. We estimate this using the bootstrap by plugging in an estimate for F.

```
E_F[θ̂] - θ_F,
```

and we use the same F̂ in both places, whether that F̂ is the empirical data or a parametric distribution.

# 11.3 THE DELTA METHOD

In many instances, we can calculate standard errors for certain quantities, but what we really need are the standard errors for related quantities.

+   • In Example 5.7, we are interested in the relative risk of cardiovascular disease, that is, the ratio of two proportions. We can compute standard errors for p̂₁ and p̂₂, but for a t interval we need a standard error for p̂₁ / p̂₂.

+   • In the Verizon example in Section 1.3, let X̄ be an estimate for μ_X, the mean repair time for the ILEC distribution, and let Ȳ be an estimate for μ_Y, for the CLEC distribution. We may be interested in quantities such the average number of repairs that are completed in 1 h (1/μ_X and 1/μ_Y) or the ratio μ_Y / μ_X of the two average repair times. We would naturally estimate these quantities by 1/X̄, 1/Ȳ, and Ȳ / X̄, but need a way to compute standard errors for these quantities.

+   • In analyzing traffic deaths related to alcohol in Section 9.6, we may have estimates and standard errors for the logistic regression parameters α and β, but want to compute standard errors for the predicted probability of alcohol involvement in the automobile death of a 20-year old, exp(α + 20β) / (1 + exp(α + 20β)).

We could use bootstrapping to estimate these standard errors. Here, we describe another method, the delta method.

Consider first the case involving a single estimate, such as 1/μ_X. Write

```
η = g(θ),
```

where θ is a quantity whose standard error is known, η is the quantity of interest, and g is a differentiable function. The corresponding estimator is

```
η̂ = g(θ̂).
```