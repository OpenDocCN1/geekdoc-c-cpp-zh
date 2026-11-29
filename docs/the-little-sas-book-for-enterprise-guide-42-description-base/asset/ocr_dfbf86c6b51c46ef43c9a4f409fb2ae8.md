# 9.4 Correlations

The Correlations task produces correlation coefficients that measure relationships between numeric variables. A correlation coefficient of one means that two variables are perfectly correlated, while a correlation coefficient of zero means that there is no relationship between the two variables.

Here is a portion of the NWWeather data set showing the average temperature, the deviation from the normal average temperature, the inches of rain, and the number of bookings for the Fire and Ice Tours company for each month for both Seattle and Portland. Using the Correlations task, you can measure the relationship between local weather and the number of tours booked each month. In the Project Tree or Process Flow, click the data icon to make it active. Then select Tasks ➤ Multivariate ➤ Correlations from the menu bar. The Correlations window will open, displaying the Data page.

| | City | Month | AvgTemp | FromNormal | InchesRain | Bookings |
|---|---|---|---|---|---|---|
| 8 | Seattle | 8 | 66.4 | 0.8 | 0.32 | 17 |
| 9 | Seattle | 9 | 62.6 | 1.5 | 0.89 | 22 |
| 10 | Seattle | 10 | 54.3 | 1.6 | 8.96 | 20 |
| 11 | Seattle | 11 | 42.8 | -2.4 | 6.77 | 25 |
| 12 | Seattle | 12 | 41.8 | 1.1 | 3.88 | 31 |
| 13 | Portland | 1 | 44.8 | 4.9 | 7.64 | 22 |
| 14 | Portland | 2 | 44.3 | 1.2 | 2.37 | 19 |
| 15 | Portland | 3 | 50.0 | 0.4 | 5.75 | 17 |
| 16 | Portland | 4 | 50.0 | -0.4 | 4.37 | 18 |
| 17 | Portland | 5 | 57.3 | 0.2 | 1.43 | 21 |

# Assigning task roles

For correlations, variables assigned to the **Analysis variables** role will appear across the top of the table, while variables assigned to the **Correlate with** role will appear down the side of the table. If there are no Correlate with variables, then the Analysis variables will appear both across the top and down the side of the table. In this example, the three weather variables AvgTemp, FromNormal, and InchesRain have been assigned to the **Analysis variables** role, and Bookings has been assigned to the **Correlate with** role.

![](bbox=[0.361, 0.418, 0.859, 0.718])