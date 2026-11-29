# ## 10.4 Multiple Line Plots by Group

Sometimes you may want to put more than one line on a plot. If you have a grouping column, then you can create a plot that has separate lines for each value of the grouping column. For example, you may have sales figures by month for different regions and you want one plot of sales by month with a line for each region.

Here is a portion of the NWWeather data set. To create a line plot of the data with separate lines for Seattle and Portland, click the data icon in the Project Tree or Process Flow to make it active, and select Tasks ▶ Graph ▶ Line Plot. This opens the Line Plot window displaying the Line Plot page.

| | City | Month | AvgTemp | FromNormal | inchRain | Bookings |
|---|---|---|---|---|---|---|
| 7 | Seattle | 8 | 67.9 | 2.6 | 0.08 | 17 |
| 8 | Seattle | 9 | 62.6 | 1.5 | 0.89 | 22 |
| 9 | Seattle | 10 | 54.3 | 1.6 | 8.96 | 20 |
| 10 | Seattle | 11 | 42.8 | -2.4 | 6.77 | 25 |
| 11 | Seattle | 12 | 41.8 | 1.1 | 3.88 | 31 |
| 12 | Seattle | 1 | 44.6 | -4.5 | 7.64 | 22 |
| 13 | Portland | 2 | 44.3 | 1.2 | 2.37 | 19 |
| 14 | Portland | 3 | 49 | 1.8 | 5.75 | 17 |

# ### Choosing the type of line plot

Before assigning columns to task roles, you must select the type of line plot you want to create. In this example, select *Multiple line plots by group column*, and then click **Data** in the selection pane on the left to assign columns to roles.

![](bbox=[0.42, 0.35, 0.82, 0.55])

# ### Assigning task roles

For this type of plot, you need to assign one column to the **Horizontal** role and one to the **Vertical** role. Then assign the grouping column to the **Group** role. There will be one line for each unique value of the grouping column. In this example, **Month** has been assigned to the Horizontal role, **AvgTemp** to the Vertical role, and **City** to the Group role.

![](bbox=[0.42, 0.56, 0.82, 0.78])