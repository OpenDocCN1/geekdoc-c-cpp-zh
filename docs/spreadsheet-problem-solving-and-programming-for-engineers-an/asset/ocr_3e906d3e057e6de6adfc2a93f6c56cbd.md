So, the question is, then, when else can we use to judge the performance of a model? There are several alternatives; in fact, we could dedicate a complete section to this, but we will focus on what the Data Analysis Regression tool provides us.

The adjusted R^2 penalizes the use of too many parameters in the model. It is a modification of Equation 8.29 and is defined as

$$R^2_{adj} = 1 - \frac{SS_E / (n - k)}{SS_T / (n - 1)}$$ (8.32)

where, as before, k is the number of model parameters. As we increase the number of model parameters, SS_E reduces, but its denominator reduces also. Adjusted R^2 is a good choice to assess model performance if n is not too large. For large n, the impact of increasing k is limited.

The standard error of the estimate, s_e, is given by

$$s_e = \sqrt{\frac{SS_E}{n - k}}$$ (8.33)

It also has a penalty as the number of model parameters increases. It can be effective in choosing between competing models, or model building where model terms are added one at a time.

In Figure 8.28, R^2 and Adjusted R^2 are shown in the Regression Statistics block. The Multiple R value is the square root of R^2; also known as the Pearson correlation coefficient. These three values are very close to one, indicating a tiny SS_E value. This is confirmed by the s_e value of 0.00455, which is very small compared to the y values.

If we return to our spreadsheet solution for a second-order polynomial, we can compute the following values:

$$R^2 = 0.984 \quad R^2_{adj} = 0.981 \quad s_e = 0.0661$$ (8.34)

Comparing these with our values from the fifth-order polynomial model, we see that both R^2 values here are lower and the s_e value is higher. Given these values, we conclude that the fifth-order model performs better. Similar to Figure 8.26, if we add the predicted viscosity values as a plotted curve to Figure 8.28, Figure 8.30 results. We observe a very good fit.

The remaining issue we would like to address here is model adequacy. This is assessed by the appearance of systematic behavior in the residual series produced by regression. If our model is not able to account for all the systematic behavior in the output response, y, it is inadequate. This can be assessed effectively by a “residuals versus fits” plot, a plot of the residual values, e, versus the model