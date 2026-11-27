# 19.3.6 VaR in Practice: Out of Sample Test of Rolling VaR

In this example, we show how to compute a rolling historical VaR's for a given set of ETFs, leveraging the VaR coding example provided in the supplementary repository. In order to test the reasonableness of our VaR estimates, it is good practice to test them out-of-sample. Said differently, we should compare the estimates for VaR that we estimate to the ensuing, actual returns in the subsequent period. In the following chart, we do this by plotting the 5% VaR estimate for a set of ETFs, as well as an equally weighted portfolio, over rolling periods:

![](bbox=[0.253, 0.273, 0.726, 0.513])

In this example we use a simple historical VaR calculation in order to compute the VaR estimate for each day, however, this could easily be replaced with another technique introduced in the chapter. Because we are focusing on a daily VaR that means comparing the calculated VaR to the following day's returns. In the following chart, we then compare this rolling estimated VaR for the equally weighted portfolio to its one-day forward returns:

![](bbox=[0.253, 0.673, 0.726, 0.913])