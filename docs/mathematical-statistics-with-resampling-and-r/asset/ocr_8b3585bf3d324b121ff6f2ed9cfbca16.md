In the American Community Survey in Example 4.10, 30% of a sample of size 64 is 19.2 people, so the example is really asking for the probability of at least 20 people having a bachelor's degree.

```
P(X \ge 19.2) = P(X \ge 20)
= P(X > 19.5)
\approx P\left( Z > \frac{19.5 - (64)(0.28)}{\sqrt{64(0.28)(0.72)}} \right)
= P(Z > 0.440) = 0.330.
```

The probability that at least 20 people have a bachelor's degree is about 33%; in contrast, the estimate without the correction was 36%, and the exact answer is 32.4%. In the Example 4.11,

```
P(X \le 25) = P(X < 25.5)
\approx P\left( Z < \frac{25.5 - 36}{\sqrt{120(0.3)(0.7)}} \right)
= P(Z \le -2.092) = 0.018.
```

This is even further off than without the continuity correction! It turns out that the CLT is not very accurate for skewed distributions unless sample sizes are much larger, especially in the tails of distributions, and with a z-score of -2.092, we are fairly far in the tail. We will discuss the accuracy of the CLT in more detail later. In this case, we fixed a small error in a direction that exacerbated a larger error. Applying the same method elsewhere in the distribution would generally not be so unlucky.

# Example 4.12

According to the Centers for Disease Control, about 22.9% of adults in Kentucky are everyday smokers. In a random sample of 700 adults in Kentucky, what is the probability that between 150 and 170 of them are everyday smokers?

# Solution

Let X denote the number of everyday smokers in the sample. Then $X \sim 700 \times 0.229$, with expected value $np = 700 \times 0.229 = 160.3$ and standard error $\sqrt{700(0.229)(1 - 0.229)} = 11.117$. We find

```
P(150 \le X \le 170) = P(149.5 < X < 170.5)
= P\left( \frac{149.5 - 160.3}{11.117} \le Z \le \frac{170.5 - 160.3}{11.117} \right)
\approx \Phi(0.9175) - \Phi(-0.9715) = 0.655.
```

# 4.3.3 Accuracy of the Central Limit Theorem

The usual rule of thumb, found in most textbooks, is that the CLT is reasonably accurate if $n \ge 30$, unless the data are quite skewed. For binomial data, the common