of the three complexity metrics is most correlated to the LOC. The values of the Pearson product-moment correlation coefficient of Cyclomatic complexity, coupling, and response to LOC are 0.92, 0.952, and 0.8, respectively.

Therefore, the Cyclomatic metric is chosen to be the first factor to be included in the set of the independent variables, and the multiple regression analysis is performed. The P-value of the F test is 5.89E-06, again less than 0.05. The linear relationship is established. The model is shown in Table 2, where X1 is the function points and X2 is the value of Cyclomatic metric. After we add the response metric, the coefficient of determination is improved to 0.9019, much better than that of the simple function point model in Table 1. This is a strong indication of the importance of taking complexity factors into account when estimating software sizes.

Table 2. The regression model with the response factor

| | coefficient | standard error | t test | P-value |
|---|---|---|---|---|
| intercept | 0 | #N/A | #N/A | #N/A |
| X1 | 15.4119 | 7.1176 | 2.1653 | 0.0532 |
| X2 | 76.3488 | 18.3776 | 4.1545 | 0.0016 |

Next, we put the second most correlating factor, the response metric, into the multiple regression analysis. The P-value of the F test is shown 4.62E-05. Thus the linear relationship is established. The model is shown in Table 3, and the coefficient of determination is improved to 0.9023, a little better than that of the model in Table 2.

Table 3. The regression model with the response and the cyclomatic factors

| | coefficient | standard error | t test | P-value |
|---|---|---|---|---|
| intercept | 0 | #N/A | #N/A | #N/A |
| X1 | 14.7241 | 8.2948 | 1.7751 | 0.1063 |
| X2 | 73.9682 | 23.0057 | 3.2152 | 0.0092 |
| X3 | 7.1286 | 37.7672 | 0.1888 | 0.8541 |

At last, we add the coupling metric to the regression analysis. The P-value of the F test is 0.000205, and the linear relationship is established. The model is shown in Table 4, and the coefficient of determination is improved to 0.9094, again just a little better than that of the model in Table 3. It seems to suggest that these complexity metrics are not totally independent from one another.

Table 4. The regression model with all three factors

| | coefficient | standard error | t test | P-value |
|---|---|---|---|---|
| intercept | 0 | #N/A | #N/A | #N/A |
| X1 | 13.5583 | 8.5319 | 1.5891 | 0.1465 |
| X2 | 72.5333 | 23.4113 | 3.0982 | 0.0128 |
| X3 | 1.65833 | 38.8783 | 0.0427 | 0.9669 |
| X4 | 33.8083 | 40.1782 | 0.8415 | 0.4219 |