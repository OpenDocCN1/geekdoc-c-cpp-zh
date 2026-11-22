Intel Xeon Phi overtake GPUs? And will languages keep pace with the advances in hardware?

For this reason, software packages that span more than one type of hardware, and can be used from more than one type of programming language, have great appeal. The Thrust package, the topic of Chapter 7 and some of the later sections, epitomizes this notion. The same Thrust code can run on either multicore or GPU platforms, and since it is C++ based, it is accessible from R or most other languages. In short, Thrust allows us to “hedge our bets” when we develop parallel code.

Message-passing software systems, such as R’s snow, Rmpi and pbdR, have much the same advantage, as they can run on either multicore machines or clusters.

# 1.4 Extended Example: Mutual Web Outlinks

So, let’s look at our promised concrete example.

Suppose we are analyzing Web traffic, and one of our questions concerns how often two websites have links to the same third site. Say we have outlink information for n Web pages. We wish to find the mean number of mutual outlinks per pair of sites, among all pairs.

This computation is actually similar in pattern to those of many statistical methods, such as Kendall’s $\tau$ and the U-statistic family. The pattern takes the following form. For data consisting of n observations, the pattern is to compute some quantity g for each pair of observations, then sum all those values, as in this pseudocode (i.e., outline):

```
sum = 0.0
for i = 1,...,n-1
    for j = i+1,...,n
        sum = sum + g(obs.i, obs.j)
```

With nested loops like this, you’ll find in this book that it is generally easier to parallelize the outer loop rather than the inner one. If we have a dual core machine, for instance, we could assign one core to handle some values of i in the above code and the other core to handle the rest. Ultimately we’ll do that here, but let’s first take a step back and think about this setting.