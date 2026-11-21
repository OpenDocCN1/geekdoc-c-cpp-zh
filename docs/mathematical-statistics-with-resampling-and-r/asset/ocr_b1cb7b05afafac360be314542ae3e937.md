For instance,

\( P(X \ge x) = \sum_{i=x}^n \binom{n}{i} p_0^i (1-p_0)^{n-i} \).

For the two-sided test, we double this probability to obtain the \( P \)-value.

# 8.1.2 Comparing Two Populations

In the previous section, we discussed significance testing when there was one population of interest. However, the same ideas apply when comparing two populations.

**Example 8.4** We return to the North Carolina babies case study. The mean and standard deviation of the weights of the \( n_1 = 898 \) babies born to nonsmoking mothers are \( \bar{x}_1 = 3472 \) and \( s_1 = 479 \) g, whereas the mean and standard deviation of the weights of the \( n_2 = 111 \) babies born to smoking mothers are \( \bar{x}_2 = 3257 \) and \( s_2 = 520 \) g. Is the observed mean difference in weights of \( \bar{x}_1 - \bar{x}_2 = 215 \) g easily explained by chance, or is there a real difference in the mean weights of North Carolina babies born to nonsmoking and smoking mothers in 2004 (see Figure 8.11)?

Let \( \mu_1 \) and \( \mu_2 \) denote the true mean weight of babies born to nonsmoking and smoking mothers, respectively. We consider the hypotheses

\( H_0: \mu_1 = \mu_2 \text{ versus } H_a: \mu_1 > \mu_2 \).

As in Section 7.1.3, if we assume that the distribution of weights is normal for babies born to both non-smoking and smoking mothers, then the statistic

\( t = \frac{(\bar{x}_1 - \bar{x}_2) - (\mu_1 - \mu_2)}{\sqrt{s_1^2/n_1 + s_2^2/n_2}} \)

has approximately a \( t \) distribution with degrees of freedom given by Equation 7.11. For these data, the statistic is

\( t = \frac{3471.912 - 3256.910}{\sqrt{478.5524^2/898 + 520.4788^2/111}} = 4.14 \text{ with} \)

\( v = \frac{(479^2/898 + 520^2/111)^2}{(479^2/898)^2/(898-1) + (520^2/111)^2/(111-1)} = 134.011 \)

degrees of freedom. If the null hypothesis is true (\( \mu_1 - \mu_2 = 0 \)), then the chance of obtaining a statistic as extreme as 4.14 is \( P(t \ge 4.141) = 0.00003 \). Thus, if there really is no difference in mean weights, then the samples we obtained are rare—random chance alone would give a test statistic that large, less than 3 out of a 100, 000