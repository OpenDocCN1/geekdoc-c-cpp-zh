![](bbox=[0.15, 0.1, 0.85, 0.54])

# Figure 6.21 Sensitivity Analysis (third-order meta-algorithmic pattern)

(2) confusion matrix behavior, and (3) selection among multiple meta-algorithmic pattern options (Figure 6.21).

Correlation is often useful: meta-algorithmic patterns such as Voting make use of the consensus that correlation among generators provides. However, highly correlated generators do not, as a rule, explore the entire input space much more effectively than one of the (correlated) generators by itself. Thus, highly correlated generators can be effectively combined along the lines shown in Section 6.4.3 for the Confusion Matrix for Feedback pattern in order to reduce the dimensionality of the meta-algorithmic system. Reducing the number of generators through the combining of highly correlated generators is thus one incarnation of the Sensitivity Analysis pattern.

As a different means of reducing the number of generators, another Sensitivity Analysis approach can be used to identify one or more stable points within the solution space. This approach targets an optimally robust—rather than accurate—system, and as such often reduces the amount of training data that is required. This aspect of sensitivity analysis investigation is performed using the confusion matrix. The off-diagonal elements of the confusion matrix, C, are investigated. When all of the Cij ≈ Cji, where i ≠ j, this is an indication of generator