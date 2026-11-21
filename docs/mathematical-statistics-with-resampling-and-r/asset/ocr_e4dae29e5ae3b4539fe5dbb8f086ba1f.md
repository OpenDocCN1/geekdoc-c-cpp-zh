Similarly, you thought that P(θ = 0.7) = 0.25, that is, there was a 25% chance that in the long run you would win an average of 70% of the games.

$$P(\theta = 0.7 | WLL) = \frac{\text{Prior} \times \text{Likelihood}}{P(WLL)}
= \frac{0.25 \times 0.063}{0.0862}
= 0.1827$$

so now you think there is an 18.28% chance of winning 70% of games.

Before the games, you thought your overall chances of winning were

$$E[\theta] = \sum \theta \times \text{Prior} = \sum_{i=0}^{10} \theta_i \times P(\theta_i) = 0.598,$$

almost 60%. Now, you think they are

$$E[\theta | WLL] = \sum \theta \times \text{Posterior} = \sum_{i=0}^{10} \theta_i \times P(\theta_i | WLL) = 0.523;$$

you still think you are better!

```
R Note:
> theta <- seq(0, 1, by = .1)
> prior <- c(0, .02, .03, .05, .1, .15, .2, .25, .15, .05, 0)
> likelihood <- theta * (1 - theta)^2
> constant <- sum(prior * likelihood)
> posterior <- prior * likelihood / constant
> theta
 [1] 0.000000000 0.180802228 0.044568245 0.085306407 0.167130919
 [6] 0.217618384 0.222841226 0.182799443 0.055710306 0.005222841
 [11] 0.000000000
> sum(theta * prior)     # prior mean
[1] 0.598
> sum(theta * posterior) # posterior mean
[1] 0.5229805
```

But what if you play five more times and lose three more? There are two different ways to calculate this—either start from scratch and use all the data, or use the current posterior as a new prior and work with just the new data. They are equivalent. Results are shown in Figure 10.1, using the following R code. Your posterior mean is now 0.49—you are not so cocky any more!