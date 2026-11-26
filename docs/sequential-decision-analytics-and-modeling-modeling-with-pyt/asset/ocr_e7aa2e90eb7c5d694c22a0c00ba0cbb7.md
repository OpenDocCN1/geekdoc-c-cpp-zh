are many complex problems where this is not possible. For example, even Equation (14.9) required that we use the trick of using a sampled representation of the continuous random variable \(\rho^{true}\). Without this, we would have had to introduce an integral over the density for \(\rho^{true}\).

Another approach, which is much easier and extends to even more complicated situations, uses Monte Carlo sampling to generate \(\hat{R}_{t+1}\) and \(\hat{X}_{t+1}\). This process is outlined in Figure 14.1, which produces a sample \(\hat{X}_{t+1}^1, \dots, \hat{X}_{t+1}^N\) (and corresponding \(\hat{R}_{t+1}^1, \dots, \hat{R}_{t+1}^N\)). We can now approximate the random variable \(\hat{X}_{t+1}\) with the set of outcomes \(\hat{X}_{t+1}^1, \dots, \hat{X}_{t+1}^N\), each of which may occur with equal probability.

+   - Step 1. Loop over iterations \( n = 1, \dots, N \):
+   - Step 2a. Generate a Monte Carlo sample \( r^n \sim \hat{R}_{t+1}(x^{enroll}) \) from the Poisson distribution given by Equation (14.8).
+   - Step 2b. Generate a Monte Carlo sample of the true success probability \( \rho^n \sim \rho^{true} \).
+   - Step 2c. Given \( r^n \) and \( \rho^n \), loop over our \( r^n \) patients and generate a 0/1 random variable which is 1 (that is, the drug was a success) with probability \( \rho^n \).
+   - Step 2d. Sum the successes and let this be a sample realization of \( \hat{X}_{t+1}^n \).
+   - Step 3. Output the sample \( \hat{X}_{t+1}^1, \dots, \hat{X}_{t+1}^N \).

Figure 14.1: A Monte Carlo-based model of the clinical trial process.

# 14.4 Designing policies

We are going to use this problem to really understand our full stochastic lookahead policy which we first introduced in Chapter 7, given by