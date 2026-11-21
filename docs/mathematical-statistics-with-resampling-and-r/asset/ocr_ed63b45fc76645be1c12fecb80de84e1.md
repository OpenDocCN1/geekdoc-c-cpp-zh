for all North Carolina babies born in 2004; this is probably not the same as the sample mean. We have already mentioned that different samples of the same size will yield different sample means, so how can we gauge the accuracy of 3448.26 as an estimate to \(\mu\)?

If we knew the sampling distribution of sample means for samples of size 1009 from the population of all 2004 North Carolina births, then this would give us an idea of how means vary from sample to sample, for the standard error of the sampling distribution tells us how far we deviate from the population mean \(\mu\). But of course, since we do not have *all* the birth weights, we cannot generate the sampling distribution (and if we did not have all the weights, we would know the true \(\mu\)).

The bootstrap is a procedure that uses the given sample to create a new distribution, called the bootstrap distribution, that approximates the sampling distribution for the sample mean (or for other statistics).

We will begin by considering only a small subset of the birth weights—three observations, 3969, 3204, and 2892.

To find the bootstrap distribution of the mean, we draw samples (called *resamples* or *bootstrap samples*) of size \(n\), with replacement, from the original sample and then compute the mean of each resample. In other words, we now treat the original sample as the population. For instance, Table 5.1 shows all \(3^3 = 27\) samples of size 3, taking order into account (the notation \(x^*\) indicates a resampled observation, and \(\bar{x}^*\) or \(\bar{\theta}^*\) the statistic for a bootstrap sample).

The idea behind the bootstrap is that if the original sample is representative of the population, then the bootstrap distribution of the mean will look approximately like the sampling distribution of the mean; that is, have roughly the same spread and shape. However, the mean of the bootstrap distribution will be same as the mean of the *original sample* (Theorem A.5), not necessarily that of the original population.

# THE BOOTSTRAP IDEA

The original sample approximates the population from which it was drawn. So resamples from this sample approximate what we would get if we took many samples from the population. The bootstrap distribution of a statistic, based on many resamples, approximates the sampling distribution of the statistic, based on many samples.

Thus, the standard deviation of all the resample means listed in Table 5.1 is 266 and we use this value as an estimate of the actual standard error (standard deviation of the true sampling distribution).

Of course, it is hard for three observations to accurately approximate the population. Let us work with the full data set: we draw resamples of size \(n = 1009\) from the 1009 birth weights and calculate the mean for each.

There are now \(1009^{1009}\) samples, (too many for exhaustive calculation. Instead, we draw randomly, of size 1009 with replacement from the data, and calculate the mean for each. We repeat this many times, say 10,000, to create the bootstrap distribution. You can imagine that there is a table like Table 5.1 with \(1009^{1009}\) rows, and we are randomly picking 10, 000 rows from that table.