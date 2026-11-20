Note for r.v. X with mean 0, Var(x) = E[x^2]. Hence, for the r.v. fr(x)-fr(y):

E[(fr(x)-fr(y))^2] = ||x-y||_2^2

Therefore, (fr(x)-fr(y))^2 is an unbiased estimator for the squared distance b/w x & y.

Now that just preserves the distance in expectation, but we want to Do this for all (2) distances & we want to Do this with high probability.

So instead of picking one r let's Pick Q vectors r_1...r_Q in R^k Then we'll get Q independent estimates of ||x-y||_2^2 & take the average=mean of these estimates.

By a Chernoff-type inequality we'll get that d = O(1/eps^2 log n) suffices, to preserve all (2) distances within (1 +/- eps)-factor.