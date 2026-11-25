of -1 we know the probability must be below 50%. If the table just has negative values and we have a positive z-score, we just find the value with the same absolute value and then subtract the probability from 1. For example, if our z-score is 1, we locate the probability for -1, which is 0.159. Then we subtract 0.159 from 1 (1 - 0.159) and we get a probability of 0.841 (or 84.1%). If the table just has positive values and we have a negative z-score, we just go through the same process - a z-score of 1 has a probability of 0.841, then we subtract from 1 and we are left with 0.159 (the probability for a z-score of -1).

Let's do an example using a favourite classroom character, Drinky Time Squirrel. Drinky Time Squirrel wants to know whether his beer drinking is excessive in the Glasgow squirrel population. Drinky Time Squirrel consumes 20 pints a week (x), while the mean squirrel consumption is 10 pints a week (μ) and the standard deviation is 4 pints a week (σ). Let's calculate the z-score:

```
z = (20 - 10) / 4 = 2.50
```

We next look up the probability in a Z-distribution table and find a probability of 0.994 (or 0.006 in a negative z-score table). We interpret this as Drinky Time Squirrel drinks the same number of pints or more per week than 99.4% of the Glasgow squirrel population. This can be phrased differently by using the 0.006 probability: only 0.6% of the Glasgow squirrel population drink the same number of pints or more per week than Drinky Time Squirrel.

Drinky Time Squirrel is a bit concerned by this, but he thinks his whisky consumption is likely much less compared to the Glasgow squirrel population. He only drinks 10 whiskies a week (x), compared to 20 pints. The mean squirrel consumption is 5 whiskies a week (μ) and the standard deviation is 2.5 whiskies a week (σ). Let's calculate the z-score:

```
z = (10 - 5) / 2.5 = 2.00
```

We next look up the probability in a Z-distribution table and find a probability of 0.977 (or 0.023 in a negative z-score table). We interpret this as Drinky Time Squirrel drinks the same number of whiskies or more per week than 97.7% of the Glasgow squirrel population. This can be phrased differently by using the 0.023 probability: only 2.3% of the Glasgow squirrel population drink the same number of whiskies or more per week than Drinky Time Squirrel. From this information, it appears that liver failure and death are imminent for Drinky Time Squirrel.

Let's move past the dead squirrel and look into how we do z-scores in R. We can calculate probability values for different z-scores using the pnorm() function in R. The pnorm() function gives us the cumulative density function for a normal distribution – the cumulative density function gives us the probability of a distribution being equal to or less than some value. We simply include the z-score value and R returns the corresponding probability. First, let's try a z-score value of 1.96. Since our z-score is positive, we know the probability must be above 50%.

```
pnorm(1.96)
```

```
[1] 0.9750021
```