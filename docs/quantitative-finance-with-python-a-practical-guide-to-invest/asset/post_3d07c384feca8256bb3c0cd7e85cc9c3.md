
- Unpredictability: Because we want the RNG to be as close to random as possible, we do not want the numbers that it generates to be predictable.

- Robustness: The output of an RNG should be robust to choice of operating system, programming language, etc. Otherwise, we will have difficulty creating robust simulations.

It should be noted that there is a natural tradeoff between reproducibility and unpredictability. Clearly, we want our numbers to be as unpredictable as possible, as that will be what makes them random. However, unpredictability can create certain practical challenges, for example when we are debugging our algorithm. As an example, if we encounter an error in our code on a specific path, if we are not able to reproduce this path tracing the underlying error will become increasingly challenging. Setting the seed in an RNG will be a critical tool for achieving reproducibility, and will make simulation algorithms much easier to validate and debug.

## 10.2.4 Generating Random Variables

In this text, the process of generating random numbers is broken into two steps. The first is generating random numbers from the simplest possible distribution, that is a uniform distribution. Uniformly distributed numbers do have some direct practical relevance in finance applications, such as when doing statistical bootstrapping. The vast majority of applications, however, will require us to generate samples from other distributions. Our second step, then, will be to learn how to transform these uniform random variables to the distribution of our choice. The most common distribution of interest might naturally be a normal distribution, as it will arise in every simulation algorithm that includes a Brownian motion component.

In this book, we take this first step of generating random numbers from a uniform distribution as given. For those interested, algorithms for building these uniform(0,1) random number generators are described in [199]. For our purposes, it is sufficient to simply call numpy's random.rand function as outlined in chapter 5. This function will return a set of independent, identically distributed (i.i.d.) uniform random samples.

Most programming languages, including Python also have functions to generate random variables from other common distributions. This includes samples from a single and multi-variate normal distribution which will be the foundation for simulation from the majority of stochastic processes. As a result, the two-step process presented here for generating random numbers can often be condensed into a single step that simply involves calling a built-in random number generator. Nonetheless, we briefly present the multi-step approach and in particular highlight two techniques for transforming random numbers in the event that the reader is required to sample from a less commonly relied on distribution and needs to leverage these methods.

## 10.2.5 Transforming Random Numbers

The two most common techniques for transforming uniform random numbers into random numbers from a desired distribution are:

- Inverse Transform Method: Enables us to transform our random numbers by inverting the Cumulative Density Function of our desired distribution.

- Acceptance-Rejection Method: Enables us to transform our random numbers by first generating samples from a known distribution and then generating an additional sample that enables us to accept or reject whether the sample is in our desired distribution.

In the following sections, we detail each technique and provide examples of using them to generate samples that are exponentially and normally distributed, respectively.

## 10.2.6 Transforming Random Numbers: Inverse Transform Technique

Recall that we are starting with a uniformly distributed number, U, between 0 and 1. That is, the process for generating U is taken as given and instead we focus on transforming U to a distribution of our choice. The key insight behind the inverse transform technique [61] is to interpret U as the point at which the cumulative probability of our desired distribution matches the random number. Clearly, just like U, the CDF for any distribution is also defined only on the interval between 0 and 1. It is also uniformly distributed over that interval. Put another way, we can think of U as a random percentile and notice that this percentile is uniformly distributed.

To be more precise, let X be a random sample from the distribution of our choice. The inverse transform method chooses X such that:

```
X = F^{-1}(U) (10.10)
```

where U ~ U(0, 1) and F is the CDF of our desired distribution. Clearly, this technique will only be useful in cases where the CDF, F(x), is known and can be inverted. This turns out to be the case in many practical applications, such as for the exponential distribution, as we will see shortly.

To check that (10.10) is a valid sampling technique, let's verify that our random sample in fact comes from the desired distribution [95] [84]:

```
P(F^{-1}(U) < x) = P(U < F(x)) = F(x) (10.11)
```

It should be noted that in the second step the identity {U < F(x)} = x is used. So, (10.11) shows that the inverse transform technique does indeed create samples from our desired distribution and is a valid sampling technique.

The inverse transform technique can be applied to any distribution with a known CDF. In many cases, if the PDF is known, we can get the CDF by simply integrating the PDF either analytically or via quadrature methods. In other cases, when we know the characteristic function but not the PDF, then we can recover the CDF using FFT techniques [5]. In some cases inverting the CDF might prove challenging, and in these cases we might prefer other methods.

One of the most common uses of the inverse transform technique is for generating samples from an exponential distribution. As we introduced in the supplementary materials, the exponential distribution is the distribution that corresponds to times between jumps in a Poisson process and has a single model parameter, \(\lambda\), which controls the frequency of these jumps. We also saw, in chapter 8, that they arise in many stochastic models that contain a jump component. Consequently, generating exponential samples is a directly relevant task for quants. Additionally, the exponential distribution is characterized by an analytically tractable PDF and CDF making the inverse transform technique relatively easy to implement.

The pdf of the exponential distribution is:

```
\(f(x; \lambda) = \lambda \exp^{-\lambda x}\)
```

if \(x \ge 0\) and 0 otherwise. This pdf has a known anti-derivative which can be used to solve for the following cdf:

```
\(F(x; \lambda) = 1 - e^{-\lambda x}\) (10.12)
```

The CDF can then be inverted by solving for x in (10.12), that is:

```
\(\begin{aligned} U &= F(X) \\ &= 1 - e^{-\lambda X} \\ 1 - U &= e^{-\lambda X} \\ X &= -\frac{\log(1-U)}{\lambda} \end{aligned}\)
```

## 10.2.7 Transforming Random Numbers: Acceptance Rejection Method

Another common method for generating random samples is the acceptance-rejection method [81] which is ideal when we are trying to sample from some distribution \(f(x)\) for which it is difficult to generate random samples directly. Given that we cannot sample directly from our distribution of choice, \(f(x)\), we instead introduce another function or distribution \(g(x)\) that is more tractable and we can sample from directly. We then apply an acceptance rejection criteria to each sample that maps our sample from \(g(x)\) to \(f(x)\). Said differently, instead of sampling from \(f(x)\) directly, because it is unknown, we sample from a distribution that we do know, \(g(x)\) and use its relationship to \(f(x)\) to translate our sample.

In this method we begin by specifying some function, \(g(x)\), that is referred to as an envelope function. This function should be tractable and easy to generate samples from. We choose \(g(x)\) such that the following property holds:

```
\(f(x) \le cg(x) \quad \forall x\) (10.13)
```

for some constant \(c\). That is, we scale our function \(g(x)\) using a constant \(c\), which we get to define, so that the scaled function \(cg(x)\) is above our distribution at all points.
