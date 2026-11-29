# 9.5 Linear Regression

In SAS Enterprise Guide, you can perform many different types of regression analysis, and the models that you build can be quite complex. You can choose linear, nonlinear, logistic, and generalized linear models. In addition, within each type of regression, there are many options for customizing your analysis. This section shows how to do a simple linear regression with one dependent and one explanatory variable. You must have SAS/STAT software installed on your SAS server to perform regression analysis.

The Fire and Ice Tours company started a local advertising campaign in both Seattle and Portland. It wants to see if the money spent on advertising is increasing the number of tour bookings. Here is a sample of the AdResults data set with data for the dollars spent on advertising and the number of bookings for each month and city. A linear regression analysis will show if there is a relationship between dollars spent and bookings. In the Project Tree or Process Flow, click the data icon to make it active. Then select Tasks ▶ Regression ▶ Linear from the menu bar. The Linear Regression window will open, displaying the Data page.

| | City | Month | AdDollars | Bookings |
|---|---|---|---|---|
| 8 | Seattle | 8 | 250 | 17 |
| 9 | Seattle | 9 | 250 | 22 |
| 10 | Seattle | 10 | 325 | 20 |
| 11 | Seattle | 11 | 400 | 25 |
| 12 | Seattle | 12 | 500 | 31 |
| 13 | Portland | 1 | 325 | 25 |
| 14 | Portland | 2 | 290 | 19 |
| 15 | Portland | 3 | 250 | 17 |
| 16 | Portland | 4 | 290 | 18 |

# Assigning task roles

For a simple linear regression, you must assign one variable to the **Dependent variable** role, and one to the **Explanatory variables** role. Both the dependent and the explanatory variables must be numeric. This example tests whether the number of bookings can be explained by the dollars spent on advertising. So, the variable Bookings has been assigned to the **Dependent variable** role, and the variable AdDollars has been assigned to the **Explanatory variables** role.

![](bbox=[0.39, 0.44, 0.84, 0.7])

**Choosing statistics** Because you can perform many different types of regression analysis using this task, there are a lot of options listed in the selection pane on the left. In the Model page, you can choose the model selection method, including forward, backward, stepwise, and several methods based on R-squared. The Statistics page gives choices for additional statistics, including details on estimates, correlations, and diagnostics. For this simple example, there is no need to change the model type, or to request additional statistics.