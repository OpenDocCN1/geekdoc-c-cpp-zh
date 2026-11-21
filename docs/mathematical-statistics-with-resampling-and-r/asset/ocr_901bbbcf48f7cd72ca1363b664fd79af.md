because data may be very expensive to collect, and this would cut data requirements by 1%.

For this example, the code for the bootstrap procedure is provided on the web site https://sites.google.com/site/ChiharaHesterberg.

# ### 6.3.3 Mean Square Error

We now turn to a criterion that combined bias and variance. This is useful for comparing estimators that are not both unbiased. We may prefer an estimator with small bias and small variance over one that is unbiased but with large variances. This criterion provides a way to quantify the preference.

# #### Definition 6.5

The Mean Square Error of an estimator is MSE[θ̂] = E[(θ̂ - θ)²].

The mean square error measures the average squared distance between the estimator and the parameter. It combines bias and variance in a particular way.

# #### Proposition 6.4

MSE(θ̂) = Var(θ̂) + Bias(θ̂)².

# #### Proof

```
```
MSE(θ̂) = E[(θ̂ - θ)²]
= E[(θ̂ - E[θ̂] + E[θ̂] - θ)²]
= E[((θ̂ - E[θ̂]) + (E[θ̂] - θ))²]
= E[(θ̂ - E[θ̂])²] + 2E[(θ̂ - E[θ̂])](E[θ̂] - θ) + (E[θ̂] - θ)²
= Var(θ̂) + (Bias(θ̂))².
```
```

Also, if θ̂ is unbiased, then MSE(θ̂) = Var(θ̂). So, the unbiased estimator θ̂₁ of θ is more efficient than the unbiased estimator θ̂₂ if and only if MSE[θ̂₁] < MSE(θ̂₂].

> > **MEAN SQUARE ERROR**
> > The mean square error takes into account the variability of the estimator as well as the bias.
> > In general, when comparing two estimators θ̂₁ and θ̂₂ of θ, we are often faced with a trade-off between small variability or small bias.

# #### Example 6.15

Let X ~ Bin(n, p), n known and p unknown. The sample proportion p̂₁ = X/n is an unbiased estimator of p (see Exercises 1 and 21) with E[p̂₁] = p and Var[p̂₁] = p(1 - p)/n, and mean square error MSE[p̂₁] = p(1 - p)/n.