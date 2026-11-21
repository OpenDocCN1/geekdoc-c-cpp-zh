| Drug | Control |
|------|---------|
| 30 25 18 | 20 21 22 |

In this case, the mean difference is ((30 + 25 + 18)/3) − ((20 + 21 + 22)/3) = 3.33.

There are (6 choose 3) = 20 ways to distribute six numbers into two sets of size 3, ignoring any ordering with each set. Of the 20 possible differences in means, 3 are as large or larger than the observed 4.67; so the probability that pure chance would give a difference this large is 3/20 = 0.15.

The value of 15% is small, but not small enough to be remarkable. It is plausible that chance alone is the reason the mice in the drug group ran slower (had larger times) through the maze.

For comparison, suppose a friend claims that she can control the flip of a coin, producing a head at will. You are skeptical; you give her a coin, and she indeed flips a head, three times. Are you convinced? I hope not; that could easily occur by chance, with a 12.5% probability.

This is the core idea of statistical significance or classical hypothesis testing—to calculate how often pure random chance would give an effect as large as that observed in the data, in the absence of any real effect. If that probability is small enough, we conclude that the data provide convincing evidence of a real effect.

If the probability is not small, we do not make that conclusion. This is not the same as concluding that there is no effect; it is only that the data available do not provide convincing evidence that there is an effect. In practice, there may be just too little data to provide convincing evidence. If the drug effect is small, it may be possible to distinguish the effect from random noise with 60 mice, but not 6. More flips might make your friend’s claim convincing, though it would be prudent to check for a two-headed coin. (One of the authors had such a coin, and also had a professor who could reliably flip a coin as desired; he had earlier been a professional magician; see http://news-service.stanford.edu/news/2004/june9/diaconis-69.html.)

# 3.2 HYPOTHESES

We formalize the core idea using the language of statistical significance testing, also known as hypothesis testing.

Definition 3.1 The null hypothesis, denoted H0, is a statement that corresponds to no real effect. This is the status quo, in the absence of the data providing convincing evidence to the contrary.

The alternative hypothesis, denoted HA, is a statement that there is a real effect. The data may provide convincing evidence that this hypothesis is true.

A hypothesis should involve a statement about a population parameter or parameters, commonly referred to as θ; the null hypothesis is H0: θ = θ0 for some θ0,