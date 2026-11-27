```
c_0 = \tilde{\mathbb{E}}[e^{-rT}(S_T - K)^+]
```

```
c_0 = e^{-\int_0^T r_u du} \int_{-\infty}^{+\infty} (S_T - K)^+ \phi(S_T) dS_T
```

We have seen how to approximate integrals of the above form using quadrature and FFT. Alternatively, assuming \(\phi(S_T)\) is known and we can generate samples from it, another approach to solving this problem is **exact simulation**. To see this, let's define \(Z_i\) as a set of i.i.d. random numbers that are sampled from \(\phi(S_T)\). The fact that they are i.i.d. means that each draw from \(\phi(S_T)\) is **independent**. Additionally, this means that the draws are **identically distributed**, or come from the same distribution, namely \(\phi(S_T)\). As we will see later when we discuss variance reduction techniques, we don't necessarily need or want the samples to be independent, but we clearly will always want them to be identically distributed.

Essentially, to create a simulation based approximation, we would generate a sequence of random samples from \(\phi(S_T)\), and estimate the option value by calculating its average payoff along the paths. Mathematically, this can be expressed as:

```
c_0 \approx \frac{1}{N} \sum_{i=1}^N e^{-rT}(Z_i - K)^+
```

where \(Z_i\) is the value of the asset at expiry on the \(i^{th}\) draw from \(\phi(S_T)\) and \(N\) is the total number of simulation paths. The simulation is said to be **exact** because we can sample from the distribution directly. In most simulation applications this will not be possible. There are a few practical applications of exact simulation however, such as Bermudan Swaptions and Forward Starting Options. For Bermudan Swaptions, for example, if possible we might want to simply simulate random numbers at the discrete set of expiry dates rather than form an entire path. As we will see later, when exact simulation is not possible, we can also simulate from the underlying SDE. This type of simulation is far more common, and can also be extended to multiple dimensions.

Of course, to apply these approximations, we need to know that our estimate converges to the true solution. Fortunately it does, which we show in the next section. That means that if we use a large enough sample, we can use the average of the \(Z_i\)’s in order to estimate our expectation. As a result, a legitimate, albeit inefficient pricing technique for pricing this European option is to repeatedly sample from the density, \(\phi(x)\) and calculate the average payoff across all simulated paths.

It should be emphasized that in our applications of simulation we are using Monte Carlo to compute some expectation or integral. This expectation may depend on the asset at maturity, or may depend on the entire path of an asset. Further, the expectation may be based on a single asset or many. The power of simulation algorithms is their ability to handle complex payoffs and multi-dimensional problems seamlessly.

In this chapter we provide an overview of building simulation algorithms within an option pricing context. Those interested in a more detailed treatment should consult [84], [95] or [106].