
size of the type used in the program is sufficiently large (sometimes an int is not enough).

## RANDU

At the times of the RANDU scandal, users calling some software help desks to denounce this inappropriate behavior, got to hear the following answer: «We guarantee one number to be truly random, not that a group of these numbers are.».

## 11.4 Statistical tests

We now focus on how to evaluate the quality of (pseudo)random number generators. Essentially we want to know whether the number sequence produced with our generator really appears to be random or if it introduces correlations. Whether the latter are weak or strong, the properties of the corresponding sequence are evidently different than those of a random sequence. To answer these questions with some quantitative parameters we consider here some basic tests (for more advanced tests, see [Knuth (1969)]).

First of all, we should check some basic facts. For example, do the probability distribution first moments coincide with those of the theoretical distribution, in the limits of a large number of generated events? Given \(N\) events, the average value is estimated to be

```
\overline{x} \equiv \frac{1}{N} \sum_{i=1}^N x_i . \quad (11.2)
```

An estimate of the variance, which can be studied instead of the second moment, is given by

```
\sigma^2 = \frac{1}{(N-1)} \sum_{i=1}^N (x_i - \overline{x})^2 . \quad (11.3)
```

## Hands on 11.5 - Moments of a distribution

Compute the quantities (11.2) and (11.3) for growing values of \(N\), for different pseudo-random number generators.

![](img/570d1241c963f2cc16893c13be889b10_342_0.png)

Do the measured values tend to the theoretical predictions for large \(N\)? First, verify analytically (with pen and paper) that for a uniform distribution between 0 and 1 \(x\) tends, for large \(N\), to the exact value 1/2 and \(\sigma^2\) to the value 1/12. Do not expect \(\bar{x}\) and \(\sigma^2\), computed with \(N\) iterations, to coincide exactly with the theoretical values. Indeed, both these quantities are, in turn, random variables, depending on the extracted random numbers. Only for large \(N\) (\(N \to \infty\)) they tend toward the exact values. It is better to study the dependency on \(N\) and estimate how the differences from the theoretical value tend toward zero for large \(N\) (i.e., to assess the statistical uncertainty characterizing the numerically estimated quantities).

It is important and necessary to also verify many other more complicated aspects. For example, the pseudo-random sequences could contain dynamic correlations. These could be rather obvious, as we saw when testing the infamous RANDU, but they might also be less noticeable in other generators. It is complicated to define objective tests telling us whether a certain pattern, i.e. a repetition of group of elements arranged in a certain way, is a statistically relevant feature or whether it occurs by chance (as sometimes happens). For example, in a page full of random letters, it is possible that the series L E O appears three times. We recognize it as the word LEO, which coincidentally is the name of our best friend. Is this sequence the result of chance? Did somebody try to send us a message? It could be, but we need to decide with which probability. Probably, we just noticed the sequence LEO because we often pronounce the name of our best friend (this is typically why we remember predictions coming true, while we remove the false ones, thus letting ourselves get fooled by a horoscope and by astrology). Psychological effects strongly limit our capacity to analyze a sequence of events. Only mathematically rigorous tools can truly help us to build a coherent framework. Let us therefore discuss objective criteria to evaluate the randomness of a sequence produced by a pseudo-random number generator.

### 11.4.1 \(\chi^2\) test

Imagine we have produced a sequence of pseudo-random numbers, and we want to know how much it resembles a sequence of truly random numbers. This amounts to solving the problem of comparing an observed distribution (the one of the numbers we are generating) to an expected one (whose properties we know a priori). We have introduced this technique in Section 7.4.2, and we use it now to analyze the reliability of the pseudo-random number sequence.

In particular, we discuss how to estimate the reliability of a numeric experiment in which each extraction has \(K\) possible results. This is not the case of a uniform distribution between 0 and 1, which is a continuous distribution with an infinite number of possible values. Still, even in this case we can apply the \(\chi^2\) test (Section 7.4.2). To this end, we need to divide the possible values of the random variable, that take values between zero and one, in \(K\) groups. For example, if \(K = 100\), we can consider the first event to be the one numbers between 0 and 0.01, the second event the one of those between 0.01 and 0.02, and so on. In this way we transform our problem to one with discrete states.

Let us start by generating \(n\) pseudo-random numbers (or, similarly, producing \(n\) independent measures). Let \(p_\alpha\) be the theoretical, a priori, probability that a measure belongs to the \(\alpha\)-th interval. For example, rolling a die (\(K = 6\)), all 6 possible results have the same probability: \(p_1 = p_2 \dots = p_6 = 1/6\). Instead, using two dice, we have \(K = 11\) and the probability depends on the category: \(p_2 = 1/36\) (two can only be obtained in one way, as the sum of two ones), \(p_3 = 1/18\) (the value 3 is obtained if the first die gives 1 and the second 2, but also if the first is 2 and the second 1), \(p_4 = 1/12\) (4 can be obtained as 1 and 3, 2 and 2 or 3 and 1), and so on.

Let \(Y_\alpha\) be the number of measures which actually fall into the \(\alpha\)-th interval. We also define the following quantity

```
\(\Phi = \sum_{1 \le \alpha \le K} \frac{(Y_\alpha - np_\alpha)^2}{np_\alpha},\)
```

where the denominator is an important weight such that also less filled categories contribute in the right way to our reconstruction. The numerator can be rewritten as

```
\((Y_\alpha - np_\alpha)^2 = Y_\alpha^2 - 2np_\alpha Y_\alpha + n^2 p_\alpha^2,\)
```

and the entire argument of the sum as

```
\(\frac{Y_\alpha^2}{np_\alpha} - 2Y_\alpha + np_\alpha.\)
```

Using

```
\(\sum_\alpha p_\alpha = 1, \quad \sum_\alpha Y_\alpha = n,\)
```

we find that

```
\(\Phi = \sum_\alpha \left( \frac{Y_\alpha^2}{n p_\alpha} - 2 Y_\alpha + n p_\alpha \right)\)
\(= \frac{1}{n} \sum_\alpha \left( \frac{Y_\alpha^2}{p_\alpha} \right) - 2n + n = \frac{1}{n} \sum_\alpha \left( \frac{Y_\alpha^2}{p_\alpha} \right) - n .\)
```

\(\Phi\) characterizes our specific draw of pseudo-random numbers. We need to establish a reasonable value for \(\Phi\). If the experimentally measured value for \(\Phi\) is too small or too large, it is reasonable to suspect (and we are right to do so with a given probability) that the random number generator has some flaws, and does not faithfully represent the probability distribution we want to reproduce. First of all, remember that the degrees of freedom of the problem is

```
\(\nu \equiv K - 1\)
```

(a degree of freedom is constrained: \(\sum_\alpha Y_\alpha = n\), and given \(Y_2, \dots, Y_n\) we also know \(Y_1\)). It can be proven that (see for example [Abramowitz and Stegun (1965)]) \(\Phi\) follows the \(\chi^2\) distribution with \(\nu\) degrees of freedom. The probability \(P(\chi^2, \nu)\) that \(\Phi \le x^2\) is

```
\(P(\chi^2, \nu) = \frac{\int_0^{x^2} t^{\frac{\nu}{2}-1} e^{-\frac{t}{2}} dt}{2^{\frac{\nu}{2}} \Gamma\left(\frac{\nu}{2}\right)}, \quad 0 \le \chi^2 < \infty , \quad (11.4)\)
```

where \(\Gamma\) is Euler Gamma function. In Table 11.2 we report the values of \(\chi^2\) corresponding to the various choices of \(\nu\) (first column) and the probability \(P(\chi^2, \nu)\) (first row). The integral of the formula (11.4) cannot be calculated analytically. It is evaluated with numeric integration methods discussed in Chapter 8. Table 11.2 tells us that (due to the random fluctuations) the quantity \(\Phi\) is larger than the value indicated in a given position with the probability \(P\) given in the first row. For example, for 20 degrees of freedom, \(\Phi\) is larger than 28.41 only on average one time over ten. Knuth [Knuth (1969)] tells us we can make the following statements:

- the generator is **obviously inaccurate** if \(\Phi\) is less than or equal to the value corresponding to the probability 0.99 or if \(\Phi\) is larger than or equal to the value corresponding to the probability 0.01;
- the generator is **suspect** if \(\Phi\) is less than or equal to the value corresponding to the probability 0.95 or if \(\Phi\) is larger than or equal to the value corresponding to the probability 0.05;
- the generator is **slightly suspect** if \(\Phi\) is less than or equal to the value corresponding to the probability 0.90 or if \(\Phi\) is larger than or equal to the value corresponding to the probability 0.10.
