
- (a) Use simulation to generate an approximate sampling distribution of the mean; plot and describe the distribution.
- (b) Now, draw one random sample of size 200 from this population. Create a histogram of your sample and find the mean and standard deviation.
- (c) Compute the bootstrap distribution of the mean for your sample, plot it, and note the bootstrap mean and standard error.
- (d) Compare the bootstrap distribution to the approximate theoretical sampling distribution by creating a table like Table 5.2.
- (e) Repeat for sample sizes of n = 50 and n = 10. Describe carefully your observations about the effects of sample size on the bootstrap distribution.

- 9. We investigate the bootstrap distribution of the median. Create random samples of size n for various n and bootstrap the median. Describe the bootstrap distribution.

```
ne <- 14 # n even
no <- 15 # n odd

wwe <- rnorm(ne) # draw random sample of size ne
wwo <- rnorm(no) # draw random sample of size no

N <- 10^4
even.boot <- numeric(N) # save space
odd.boot <- numeric(N)
for (i in 1:N){
  x.even <- sample(wwe, ne, replace = TRUE)
  x.odd <- sample(wwo, no, replace = TRUE)
  even.boot[i] <- median(x.even)
  odd.boot[i] <- median(x.odd)
}

par(mfrow = c(2,1)) # set figure layout
hist(even.boot, xlim = c(-2,2)) # same x range in
# both plots
hist(odd.boot, xlim = c(-2,2)) # same x range in
par(mfrow = c(1,1)) # reset layout
```

Change the sample sizes to 36 and 37; 200 and 201; 10,000 and 10,001. Note the similarities/dissimilarities, trends, and so on. Why does the parity of the sample size matter? (Note: Adjust the x limits in the plots as needed.)

- 10. Import the data from data set Bangladesh. In addition to arsenic concentrations for 271 wells, the data set contains cobalt and chlorine concentrations.
  - (a) Conduct EDA on the chlorine concentrations and describe the salient features.
  - (b) Bootstrap the mean.
  - (c) Find and interpret the 95% bootstrap percentile confidence interval.
  - (d) What is the bootstrap estimate of the bias? What fraction of the bootstrap standard error does it represent?

The Chlorine variable has some missing values. The following code will remove these entries:

```
chlorine <- subset(Bangladesh, select = Chlorine, subset = !is.na(Chlorine), drop = T)
```

- 11. Consider Bangladesh chlorine (concentration). Bootstrap the trimmed mean (say, trim the upper and lower 25%) and compare your results with the usual mean (previous exercise).

- 12. The data set FishMercury contains mercury levels (parts per million) for 30 fish caught in lakes in Minnesota.
  - (a) Create a histogram or boxplot of the data. What do you observe?
  - (b) Bootstrap the mean and record the bootstrap standard error and the 95% bootstrap percentile interval.
  - (c) Remove the outlier and bootstrap the mean of the remaining data. Record the bootstrap standard error and the 95% bootstrap percentile interval.
  - (d) What effect did removing the outlier have on the bootstrap distribution, in particular, the standard error?

- 13. In Section 3.3, we performed a permutation test to determine if men and women consumed, on average, different amounts of hot wings.
  - (a) Bootstrap the difference in means and describe the bootstrap distribution.
  - (b) Find a 95% bootstrap percentile confidence interval for the difference of means and give a sentence interpreting this interval.
  - (c) How do the bootstrap and permutation distributions differ?

- 14. Import the data from Girls2004 (see Section 1.2).
  - (a) Perform some exploratory data analysis and obtain summary statistics on the weights of baby girls born in Wyoming and Arkansas (do separate analyses for each state).
  - (b) Bootstrap the difference in means, plot the distribution, and give the summary statistics. Obtain a 95% bootstrap percentile confidence interval and interpret this interval.
  - (c) What is the bootstrap estimate of the bias? What fraction of the bootstrap standard error does it represent?
  - (d) Conduct a permutation test to calculate the difference in mean weights and state your conclusion.
  - (e) For what population(s), if any, does this conclusion hold? Explain.

- 15. Do chocolate and vanilla ice creams have the same number of calories? The data set IceCream contains calorie information for a sample of brands of chocolate and vanilla ice cream. Use the bootstrap to determine whether or not there is a difference in the mean number of calories.

- 16. Import the data from Flight Delays Case Study in Section 1.1 data into R. Although the data are on all UA and AA flights flown in May and June of 2009, we will assume these represent a sample from a larger population of UA and AA flights flown under similar circumstances. We will consider the ratio of means of the flight delay lengths, \(\mu_{UA}/\mu_{AA}\).
  - (a) Perform some exploratory data analysis on flight delay lengths for each of UA and AA flights.
  - (b) Bootstrap the mean of flight delay lengths for each airline separately and describe the distribution.
  - (c) Bootstrap the ratio of means. Provide plots of the bootstrap distribution and describe the distribution.
  - (d) Find the 95% bootstrap percentile interval for the ratio of means. Interpret this interval.
  - (e) What is the bootstrap estimate of the bias? What fraction of the bootstrap standard error does it represent?
  - (f) For inference in this text, we assume that the observations are independent. Is that condition met here? Explain.

- 17. Two college students collected data on the price of hardcover textbooks from two disciplinary areas: Mathematics and the Natural Sciences, and the Social Sciences (Hien and Baker (2010)). The data are in the file BookPrices.
  - (a) Perform some exploratory data analysis on book prices for each of the two disciplinary areas.
  - (b) Bootstrap the mean of book price for each area separately and describe the distributions.
  - (c) Bootstrap the ratio of means. Provide plots of the bootstrap distribution and comment.
  - (d) Find the 95% bootstrap percentile interval for the ratio of means. Interpret this interval.
  - (e) What is the bootstrap estimate of the bias? What fraction of the bootstrap standard error does it represent?

## 6 ESTIMATION

In Section 3.8, we modeled the number of home runs with a Poisson distribution. There, we used the sample mean as an estimate of the parameter \(\lambda\), the expected value of the Poisson random variable. Elsewhere, we have used the sample mean as an estimate for the true population mean and the sample proportion as an estimate of the true population proportion. Intuitively, these all seem to be very reasonable choices. In this chapter, we will consider more rigorously the nature of these choices and consider some general procedures for estimating parameters. In addition, we will consider properties that we would want an estimator to have.

### 6.1 MAXIMUM LIKELIHOOD ESTIMATION

We begin with a very general procedure, maximum likelihood estimation (MLE). This has a number of nice properties, of which we will mention one now: the answers it gives are reasonable, typically giving the answers that just make sense, and it never gives impossible answers.

Suppose a friend tells you she has a total of 25 chocolate chip or oatmeal raisin cookies in a bag. She also tells you that the number of chocolate chip cookies is either 2 or 20. If you draw out a cookie at random from the bag and see it is chocolate chip, what do you think is more likely the truth, that there are 2 or 20 chocolate cookies? Based solely on your one data point, the chocolate chip cookie, it seems that 20 chocolate cookies is more likely than 2 chocolate cookies. This is the idea behind maximum likelihood estimation—what value of a parameter is most consistent with the data, in that it makes the data most likely?

### 6.1.1 Maximum Likelihood for Discrete Distributions

Suppose you buy a weighted coin in a magic shop. It looks like a typical coin with heads and tails, but the coin is not necessarily fair. You flip the coin eight times and observe the sequence HHHTHTTH. What would be a good estimate for \(p\), the probability of heads, based on this sequence? Let \(X_i \sim \text{Bern}(p)\), where \(X_i = 1\) indicates heads. We will assume that the flips are independent. Then,

```
P(X_1 = 1, X_2 = 1, X_3 = 1, X_4 = 0, X_5 = 1, X_6 = 0, X_7 = 1, X_8 = 0)
= P(X_1 = 1)P(X_2 = 1)P(X_3 = 1)P(X_4 = 0)P(X_5 = 1)P(X_6 = 0)
\times P(X_7 = 1)P(X_8 = 0)
= p^5(1 - p)^3.
```

Since you want to find the \(p\) that makes the observed sequence most likely, it seems reasonable to find the \(p\) that maximizes the function \(L(p) = p^5(1 - p)^3\). Using calculus, compute the derivative \(L'(p) = 5p^4(1 - p)^3 + p^5 3(1 - p)^2(-1)\) and set this equal to 0. Solving for \(p\) yields \(p = 5/8\) as the most likely candidate for \(p\).

The function \(L(p) = p^5(1 - p)^3\) is called the *likelihood function* for the parameter \(p\) (Figure 6.1) and the estimate \(\hat{p} = 5/8\) is the *maximum likelihood estimate* for \(p\). (More generally,

### Definition 6.1

Let \(f(x; \theta)\) denote the probability mass function for a discrete distribution with associated parameter \(\theta\). Suppose \(X_1, X_2, \dots, X_n\) are a random sample

![](img/8b39554766b5ae2263c68dd2c62fa4d6_151_0.png)

FIGURE 6.1 Likelihood for p.
