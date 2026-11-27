assume a population distribution. Neither of these named tests is directly supported by Excel functions, although they can be constructed on a spreadsheet. We refer you to texts on applied statistics text for more information (for example, the excellent text by Montgomery and Runger, 2018).

These two examples of comparing against a standard, for the mean and the variance, are the most commonly encountered. Tests involving other distributions are also possible and follow the same scheme.

# ## 8.3.2 Hypothesis Tests Comparing Two Samples

Tests involving two samples are highly important in engineering and science. The concept is making claims that the samples are different in a characteristic, such as mean for central tendency and variance for variability. In many cases, these can be called “before and after” tests. Changes are made to a process or procedure, and it is essential to evaluate whether characteristics of a product or result have been affected. An advantage here is that Excel provides tools to implement these tests.

A hypothesis test on means for two data sets, A and B, can be formulated as follows:

+   - H₀: μₐ = μᵦ
+   - H₁: μₐ > μᵦ or μᵦ > μₐ depending on the data

The latter hypothesis can also be stated in a two-sided format:

+   - H₁: μₐ ≠ μᵦ

However, for most practical situations, our data indicate one or the other of the previous H₁ options.

An additional consideration for the test on means is whether the variabilities of the populations representing A and B are equal or distinct. When they appear to be equal, both samples can be combined to obtain a better estimate of σ̂ (or σ), and this leads to a more discriminative or tighter test. This motivates the need for a test on variances that is often applied to the two samples ahead of the test on means to determine the assumption of equal variances.

Excel's Data Analysis tools provide tests for all these situations. We summarize them here:

+   - F-test Two-Sample for Variances
+   - t-test Two-Sample Assuming Equal Variances
+   - t-test Two-Sample Assuming Unequal Variances
+   - z-test Two-Sample for Means

The z-test can be used when the sample sizes are large, and the t distribution is approximately equal to the standard normal distribution.