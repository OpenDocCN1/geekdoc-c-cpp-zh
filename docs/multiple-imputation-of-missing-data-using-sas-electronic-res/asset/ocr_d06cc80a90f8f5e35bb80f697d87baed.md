process with discussion of the relevant command syntax and interpretation
of output.

PROC MI provides the user several choices for the imputation of missing
values for classification variables. The recommended choice of the method
will depend on the pattern of missing data and the nature of the
classification variable. If the missing data pattern is monotone and the
imputation model includes solely classification variables or a mixture of
classification and continuous variables, PROC MI monotone is the logical
choice of method. The monotone method will use logistic regression to
impute missing values for binary and ordinal classification variables and
the discriminant function to impute missing values for nominal
classification variables (see Chapter 2 for a review of methods).

For arbitrary missing data patterns, including imputation models with
mixtures of classification and continuous variables, the FCS method is
most often the method of choice. The iterative cycles of the FCS algorithm
will individually impute missing values for each classification variable
using the same techniques as the monotone method: logistic regression for
binary and ordinal-valued variables and the discriminant function method
for nominal classification variables. For situations where the missing data
pattern is “nearly” monotone and some variables require imputations of
a small number of missing values to complete the monotone pattern, the
MCMC method with the MONOTONE modifier can first be used to
complete the monotone pattern, followed by standard application of the
MONOTONE method to impute missing data for the remaining variables
in the filled in monotone pattern.

We do not provide an example of the well-studied practice in which the
MCMC algorithm and post-imputation rounding are used to impute
missing values for classification variables. As noted in Chapter 2,
simulation studies published in the statistical literature (Allison 2005)
have shown that this procedure can, in special cases, produce biased
results (e.g., application to binary variables in which the proportion p is
nearer to the extremes of 0 or 1). Although this method may perform
satisfactorily for some classification variable missing data problems, our
view is the logistic or discriminant imputations available in the monotone