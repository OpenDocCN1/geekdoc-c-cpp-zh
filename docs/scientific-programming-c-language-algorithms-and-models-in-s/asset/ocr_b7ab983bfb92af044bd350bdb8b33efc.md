exponential in the problem size \( N \). Alternatively, a good stochastic algorithm may find an excellent approximation to the solution in a time which is only polynomial in \( N \). As we generally only have a limited amount of computer resources at our disposal, the second approach allows us to study larger systems, albeit in an approximated way. We end this chapter with Section 19.4 where we give a series of general advices on how to optimize a program.

# 19.1 Numeric integration with the Monte Carlo method

Even if the Monte Carlo method can be applied to a wide range of problems, it is used more often for just some of them: for example, numeric integration (especially in many spatial dimensions) and optimization. We consider the first of these two problems to demonstrate the potential of the Monte Carlo method and leave the discussion of the other to Section 20.4.

In Section 8.3 we discuss how to numerically estimate, with the Monte Carlo method, a definite integral of the type

```
\( I = \int_a^b f(x) \, dx \, \)
```

where \( f(x) \) is a generic integrable function. Rewriting the integral as

```
\( \int_a^b f(x) \, dx = \int_a^b f(x) \frac{1}{P(x)} P(x) \, dx = \int_a^b s(x) P(x) \, dx \, \)
```

where \( s(x) \equiv f(x)/P(x) \), we can extract, according to the probability distribution \( P(x) \), a set of \( N \) random numbers \( x_i \) and estimate the integral by the average

```
\( I \simeq \frac{1}{N} \sum_{i=1}^N s(x_i) \. \quad (19.1) \)
```

With this method, we are free to choose the probability distribution \( P(x) \) to sample the integration interval. This choice is very important, given that the error on the estimate in equation (19.1) depends on the function \( s(x) \) we decide to use. Indeed, as the points \( x_i \) have been chosen randomly and independently from each other, the terms in the sum of (19.1) are uncorrelated. So, we can apply the central limit theorem to calculate the error on the integral estimate,

```
\( \sigma_I = \frac{\sigma_s}{\sqrt{N-1}} = \sqrt{\frac{\overline{s^2} - \overline{s}^2}{N-1}} \, \quad (19.2) \)
```