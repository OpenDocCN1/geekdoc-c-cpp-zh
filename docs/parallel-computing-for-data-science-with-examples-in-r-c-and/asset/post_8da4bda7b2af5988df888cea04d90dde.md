
![](img/190ef0eade46da319b6cb80785075a77_303_0.png)

Figure 13.1: CA Performance, Quantile Regression

```r
> forest <- read.csv("covtype.data")
# dummy for Type 1
forest <- cbind(as.integer(forest[,55]==1),forest)
> forest <- as.matrix(forest)
> nrf <- nrow(forest)
> forest <- forest[sample(1:nrf,nrf,replace=F),]
> system.time(gl <- glm(forest[,1] ~ forest[,2:11],
+                       family=binomial()))
user  system elapsed
40.174  1.754  41.977
```

Now compare that 41.977-second time to those obtained with CA run on the 16-core machine mentioned earlier, with 2, 4, 8, 12 and 16 threads,

![](img/190ef0eade46da319b6cb80785075a77_304_0.png)

Figure 13.2: CA Performance, Forest Data

as seen in Figure 13.2. The speedup starts out linear, then becomes less dramatic but still quite good, especially in light of the factors mentioned earlier.

But what about the accuracy? The theory tells us that the CA estimator is statistically equivalent to the full estimator, but this is based on asymptotics. (Though it should be noted that even the full estimator is based on asymptotics, since glm() itself is so). Let's see how well it worked here. Table 13.1 shows the values of the estimated coefficient for the first predictor variable, for the different numbers of cores (1 core again means the full-estimator case):

This is excellent agreement, even for the smallest chunk size.

| cores | \(\hat{\beta}_1\) |
|---|---|
| 1 | 0.006424 |
| 2 | 0.006424 |
| 4 | 0.006424 |
| 8 | 0.006426 |
| 12 | 0.006427 |
| 16 | 0.006427 |

Table 13.1: Coefficient Estimates

### 13.1.4.3 Example: Estimating Hazard Functions

For a continuous distribution with density \(f\) and cdf \(F\), the *hazard function* is defined as

\(h(t) = \frac{f(t)}{1 - F(t)}\)

The **muhaz** package on CRAN finds nonparametric estimates of \(h\), for either censored or uncensored data. A variety of methods is offered, with the one used here employing kernel-based density estimation, with local bandwidth determination. The details are well beyond the scope of this book, but think of a histogram with varying bin widths, with the width of any particular bin being determined by the estimated characteristics of the density function in that region. Putting technical details aside, the key points are that (a) there is lots of computation to do and (b) the computation is embarrassingly parallel (in the uncensored case, which we have here).

At first, one might guess that since this procedure is embarrassingly parallel, we don't need CA. The latter method, after all, is aimed at converting non-EP problems to EP ones--so why use it on a problem that is already EP? The answer is convenience. It would likely be quite inconvenient to rewrite the **muhaz** package for parallel computation. By contrast, if we apply CA to **muhaz**, we attain EP speed without any recoding.

So, let's see how well it does. The data set used was another famous one, the flight delay data, at http://stat-computing.org/dataexpo/2009/the-data.html. The hazard function was estimated on the variable DepDelay (departure delay). NA values were removed from the data first. Here is the result for the full estimator:

```
> x <- read.csv("2008.500k.csv", header=T)
> depdelay <- x$DepDelay
> depdelay <- depdelay[!is.na(depdelay)]
> library(muhaz)
> system.time(mhout <- muhaz(depdelay))
user system elapsed
95.365 0.220 95.612
```

Then CA was tried, with 8 nodes:

```
> library(parallel)
> cls <- makeCluster(8)
> clusterCall(cls, function() library(muhaz))
...
> source("~/ChunkAveraging.R")
> system.time(
+ mhoutca <- ca(cls, depdelay ,
+ ovf=function(zchunk, muhaz(zchunk)$haz, est[20] ,
+ estf=function(estoutchunk) estoutchunk)
+ )
user system elapsed
0.244 0.020 14.418
```

Nice results, almost a seven-fold speedup.

### 13.1.5 Non-i.i.d. Settings

As noted, the usefulness of CA stems from the statistical equivalence of \(\tilde{\theta}\) and \(\hat{\theta}\). This in turn stems from the i.i.d. nature of our data. What about other settings?

The i.i.d. assumption is central to most of statistics. One seldom sees discussion of the implications of that assumption for day-to-day data analysis, but for CA there is an important reason to bring it up. For many data sets, the physical storage has been ordered in some way.

For example, suppose in a certain data set one of the variables is gender, say consisting of 5000 men and 5000 women. The data file may have been arranged so that the first 5000 records consist of the men and the second 5000 contain the data for the women. Suppose \( r = 2 \). Then the distribution in the first chunk is different from that of the second, i.e., the chunks are not identically distributed, and the CA theory doesn't hold.

Thus, if the analyst knows or suspects that the arrangement of the data is ordered in some way, he/she should first apply a random permutation to the \( n \) records. If the matrix \(\mathbf{x}\) contains the original data, then one might run, say

```
x <- x[sample(1:n, n, replace=FALSE), ]
```

## 13.2 Bag of Little Bootstraps

This intriguing method, the _Bag of Little Bootstraps_ (BLB), is described in A Scalable Bootstrap for Massive Data, A. Kleiner, A. Talwalkar, P. Sarkar, M.I. Jordan, Journal of the Royal Statistical Society, Series B, 2013. To my knowledge, there is no publicly available code implementing BLB, and only an overview of the procedure will be presented here. (It is presumed that the reader has some familiarity with _bootstrap_ methods.)

In BLB, one also looks at chunks of the data, as in the CA method, but the chunks are chosen randomly. We select \( s \) chunks of size \( b \). For each chunk, we apply the standard bootstrap, taking \( r \) samples (with replacement) of size \( b \). We then average over all chunks. As with CA, the authors prove that for i.i.d. data, BLB produces an estimator that is asymptotically equivalent to \(\hat{\theta}\).

BLB has three tuning parameters: \( b \), \( s \) and \( r \). The above paper contains suggestions as to how to choose the values of these parameters.

## 13.3 Subsetting Variables

Consider a regression or classification setting. Instead of subsetting _observations_, i.e., rows of the data matrix, we might consider subsetting _predictor variables_, i.e., columns of the matrix. This is a form of what is called _boosting_.

Say for example we have 50 predictor variables and we wish to do prediction of a binary outcome \( Y \) using a logistic regression model, via R's `glm()` function. Instead of one single call to `glm()` using all 50 predictors, and then applying the result to predict the \( Y \) values for whatever new data we encounter in the future, we might randomly select \( k \) pairs of predictors, and apply glm() to each pair of predictors. Then for each future data point, we would generate k predictions for that point, and simply use a majority rule to predict the new Y value. For instance, if the majority of our k predictions guess the new Y to be 1, then that would be our overall guess. Instead of using just pairs of predictors, we might use triples, or in general, m predictors for each small model fitted.

The motivation generally put forth for this approach is Richard Bellman's notion of the curse of dimensionality, which asserts that prediction becomes inordinately difficult in very high dimensions, that is with a very large number of predictors. We try to circumvent this by combining many predictions, each one in a low-dimensional space.

However, in our context here, one can view the above boosting method as a way to parallelize our operations. Consider linear regression analysis, for example, with p predictors. As discussed in Section 3.4.1, for fixed sample size, the work needed is O(p^2), or O(p^3), depending on the numerical method used. This time complexity grows more than linearly with p, so boosting may save us computation time. This is especially true since we fit our k models in parallel, an embarrassingly parallel setting.

Note that unlike the CA and BLB methods, boosting does not yield a statistically equivalent estimator. But it does save us time (and may reduce the chance of overfitting, according to propensions).

This method has two tuning parameters: k and m.
