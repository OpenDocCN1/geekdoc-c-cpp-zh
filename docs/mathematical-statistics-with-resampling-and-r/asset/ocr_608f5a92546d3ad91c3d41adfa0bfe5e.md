social/behavior sciences where many data sets are based on summaries (e.g., census data for the 50 states: mean income levels, mean literacy rate, etc.).

8. Compare the roundoff error of two ways of computing sample variances. Write functions that compute (mean $(x^2$) - mean $(x)^2$) * n / (n-1) and mean $((x - \text{mean}(x))^2$) * n / (n-1) and calculate the variance of $x_1 = c, x_2 = c + 1, x_3 = c + 2$ for $c = 0, c = 10^5, c = 10^6, \dots$ using both. What do you find? Compare to the R var function.

9. Verify that $\sum_{i=1}^n (y_i - \hat{y}_i) = 0$ — that is, the average of the residuals sum to 0. Hint: Use the fact that $a$ and $b$ are solutions to $\partial g / \partial a = 0$, where $g(a, b) = \sum_{i=1}^n (y_i - (a + bx_i))^2$.

10. Let $s_y$ denote the standard deviation of the predicted $y$'s; that is, the standard deviation of $\hat{y}_1, \hat{y}_2, \dots, \hat{y}_n$. (a) Verify that $s_{\hat{y}} = r s_y$. Equation 9.13). (b) Let $s_e$ denote the standard deviation of the residuals, $e_i = y_i - \hat{y}_i, i = 1, 2, \dots, n$. Show that $s_e = \sqrt{1 - r^2} s_y$.

11. Suppose the height and weight of 30 girls in Sodor are measured. The mean and standard deviation of the heights are 46 and 7 in., respectively, and the mean and standard deviation of the weights are 94 and 15 pounds, respectively. Suppose the correlation between height and weight is 0.75. (a) Find the equation of the least-squares regression line of weight against height. (b) Find the predicted weight of a girl who is 5 ft. tall. (c) Find R-squared and give a sentence interpreting this statistic.

12. Refer to the Beer and Hot Wings Case Study in Section 1.8. (a) Create a scatter plot of beer consumed against hot wings eaten and find the correlation between these two variables. (b) Find the equation of the least-squares regression line (take hotwings as the independent variable) and give a sentence interpreting the slope. (c) Compute R-squared and state the interpretation of this statistic.

13. Figure 9.26 contains residuals plot for several least-squares regression models. Describe the unusual features.

14. Is there a relationship between female literacy and birth rate? The data set illiteracy contains data on a sample of countries where female illiteracy is more than 5%. The variable illit is the percentage of women over 15 years of age who are illiterate (2003) and the variable Births is the number of births per woman in that country (2005).4