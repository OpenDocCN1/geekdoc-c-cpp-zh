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
   p = (f / c g)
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

However, instead of working directly with f(x) let's consider sampling from the absolute value of the normal distribution. By symmetry, the probability of standard