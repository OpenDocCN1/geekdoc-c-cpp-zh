
That is, cg(x) envelopes f(x). The ratio of f(x) to our envelope function, cg(x), will then define our acceptance-rejection criteria.

More precisely, to apply this method, we generate a sample from g(x), which we know to be a tractable function, and accept this as a random sample from f(x) with probability f(x)/cg(x). To determine whether to accept or reject the sample, we then use a U(0,1) and accept if u <= f(x)/cg(x). The following pseudocode shows a sketch of how an acceptance-rejection sampling algorithm would be written:

```
N = 10000
samples = rep(0, N)
j = 1
for i = 1, ..., N
   X = GenerateSampleFromGx()
   U = GenerateRandomUniform()
   f = EvaluateFx(X)
   g = EvaluateGx(X)
   p = (f / cg)
   if (U < p)
      samples(j) = X
      j = j + 1
   end if
end for loop
```

As we can see clearly from the coding template, to generate a random sample using this method we need to generate two random numbers: one from our envelope function and another that is U(0, 1), which is used for the accept-reject decision. Further, each draw we reject is completely discarded and not included in our simulation. This means that we are generating two random numbers for the chance to generate a single sample from f(x). In practice, if samples are rejected, then more than two samples on average will be required to generate a single sample from f(x).

A consequence of this is that when using this method we should choose our envelope function such that as many samples as possible are accepted. If a large portion of the samples are rejected, then this method will be inefficient. This means choosing c in (10.13) such that we maximize the portion of accepted samples. It also means choosing envelope functions, g(x) that closely resemble the desired distribution f(x).

To see how acceptance-rejection works in action, let's consider the common task of generating a standard normal random sample. This is clearly of direct relevance as normal random samples will need to be generated when simulating from any model that includes a Brownian motion component in its SDE. As detailed in the supplementary materials, the PDF for the standard normal distribution is:

f(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}} (10.14)

However, instead of working directly with f(x) let's consider sampling from the absolute value of the normal distribution. By symmetry, the probability of standard normal random variable \( Z \) and \( -Z \) are equal for all \( Z \). As a result, we can choose to work with the PDF of \( |Z| \), which is:

\( f(x) = \frac{2}{\sqrt{2\pi}} e^{-\frac{x^2}{2}} \) (10.15)

Next, we need to define our envelope function. This decision is a bit subjective as there are many possible functions that we could choose as \( g(x) \) that would be tractable enough to simulate from and could envelope \( f(x) \) with the proper choice of \( c \). However, we also want to choose our envelope function such that our algorithm is as efficient as possible. This means having the maximum percentage of samples accepted. For example, a uniform distribution could theoretically be used as an envelope function for a standard normal, however, that would be highly inefficient. It turns out that an exponential density with mean 1 better matches the characteristics of (10.15). This means defining our envelope function, \( g(x) \), as:

\( g(x) = e^{-x} \) (10.16)

Recall that in the last section we saw that we can easily sample from an exponential distribution using the inverse transform technique. The next step is to choose \( c \) such that (10.13) is satisfied. To do this, we want to find the point at which the ratio between \( f(x) \) and \( g(x) \) is maximized. We know the ratio can be written as:

\( \frac{f(x)}{g(x)} = \frac{2}{\sqrt{2\pi}} e^{x - \frac{x^2}{2}} \) (10.17)

Again, we want to find the upper bound for this ratio. Once we've done that, we can choose \( c \) such that \( f(x^*) = cg(x^*) \) at this upper bound. Said differently, we can choose \( c \) such that 100% of the samples are accepted at the upper bound. To do this, we maximize \( \frac{f(x)}{g(x)} \) and set \( c \) such that:

\( \frac{f(x^*)}{cg(x^*)} = 1 \) (10.18)

\( \frac{f(x^*)}{g(x^*)} = c \) (10.19)

As the first term is a constant and the exponential function is monotonic, we can determine the maximum by focusing on the value in the exponent. Differentiating the exponent in (10.17), we can see that it reaches a maximum at \( x^* = 1 \). Therefore, in accordance with (10.19), we can set \( c = \sqrt{\frac{2e}{\pi}} \), which then makes our acceptance rejection criteria equal to:

\( \frac{f(x)}{cg(x)} = e^{-\frac{(x-1)^2}{2}} \) (10.20)

As this equation can then be used as the acceptance-rejection criteria, we have now developed a framework for sampling \( |Z| \) based on the acceptance-rejection method and an exponential envelope function. The final step then, is to determine the sign of \( Z \) which can be done via symmetry. In particular, we can generate another uniform random sample and assign a positive or negative sign based on if it is above or below 0.5.

To summarize, the following list shows the steps needed to generate a standard normal via acceptance-rejection:

- (i) Generate X from an exponential distribution via the inverse transform technique.
- (ii) Generate u1 from U(0, 1)
- (iii) Accept the sample if u1 < e^{-(X-1)^2 / 2}. Set |Z| = X. Otherwise reject and go back to the beginning.
- (iv) Generate u2 from U(0, 1). If u2 < 0.5 then Z = |Z|. Otherwise set Z = -|Z|.

Note that in this case we needed to generate 3 random samples in order to hopefully generate a single standard normal:

- An exponential random sample
- A U(0, 1) to determine whether to accept or reject the exponential sample.
- A U(0, 1) to determine the sign of the standard normal sample.

As this approach requires generating three random samples in order to potentially generate a standard normal, it is generally not seen as the most efficient option. Nonetheless, it is an effective use of the acceptance-rejection method on a distribution of direct relevance. Information on other methods for sampling standard normals is provided in the next section.

## 10.2.8 Generating Normal Random Variables

Earlier we saw that we can use the acceptance-rejection method to generate samples from a standard normal distribution. This was not the most efficient approach, however, as it required multiple random samples to be created, one from an exponential distribution and two from a uniform distribution in order to generate a single sample from a normal distribution7. The acceptance-rejection method is only one of many methods for accomplishing this, and this lack of efficiency makes it an unattractive method in practice. Other methods for generating standard normals include:

- Rational Approximation Method
- Box-Muller Method
- Marsaglia's Polar Method

We omit the details of these methods in this text, and in practice these algorithms can be taken as given, however, they are documented in [95] for those interested.

Once we have standard normal random numbers, we can transform them to be normally distributed with an arbitrary mean, \(\mu\) and variance, \(\sigma^2\) using the following well-known equation:

\(X = \mu + \sigma Z\) (10.21)

where \(Z \sim \mathcal{N}(0,1)\) and therefore, \(X \sim \mathcal{N}(\mu, \sigma)\)

At this point we know how to generate uncorrelated standard normals. This helps us to generate a full path of \(dW\)’s as each increment is independent. It does not help us simulate the path of multiple correlated assets. This naturally arises in stochastic volatility models that are defined by two correlated Brownian motions for the asset and its volatility. It will also arise for any simulation based on more than one underlying asset. As a result, in addition to being able to generate random normal samples with a given mean and variance, we also will need to be able to generate samples from a multi-variate normal distribution. That is, we need to be able to generate correlated random normals. In order to do this, we need to know how to transform (10.21), into a series of correlated random variables that follow a joint normal distribution.

To see how this can be accomplished, let’s consider the two dimensional case. That is, let’s start with the case of drawing two correlated normals with means \(\mu_1\) and \(\mu_2\), variances \(\sigma_1^2\) and \(\sigma_2^2\) and correlation \(\rho\). The first step in doing this, is to generate two uncorrelated random normals, \(Z_1\) and \(Z_2\) using (10.21). We then need to transform these two samples so that they are correlated using correlation coefficient \(\rho\).

For the first sample, we can simply generate as we did before, that is:

\(X_1 = \mu_1 + \sigma_1 Z_1\) (10.22)

where \(Z_1 \sim \mathcal{N}(0,1)\).

For the second sample, we cannot simply use \(Z_2\) otherwise the normals would be uncorrelated. Instead, we can create our second sample as part of \(Z_1\) and part of \(Z_2\). In particular, if we select \(X_2\) such that [84]:

\(X_2 = \mu_2 + \sigma_2 \left( \rho Z_1 + \sqrt{1 - \rho^2} Z_2 \right)\) (10.23)

then we can see that \(X_2\) has the desired mean and variance properties, as well as the appropriate correlation to \(X_1\). Consequently, bi-variate normal random numbers with arbitrary means, variances and correlation can be created using (10.22) and (10.23). This approach can be generalized to \(N\) correlated random numbers using the following formulas:

\(X = \mu + \sqrt{\Sigma} Z\) (10.24)
