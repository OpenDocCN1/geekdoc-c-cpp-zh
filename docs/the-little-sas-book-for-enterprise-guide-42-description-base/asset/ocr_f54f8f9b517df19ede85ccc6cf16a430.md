# 5.7 Creating a Filter with Advanced Expressions

You can accomplish a lot with basic filters, but sometimes you need more advanced filters containing functions or more complex logic. For these cases, you can create an advanced filter. Advanced filters can be created in the Query Builder or the Filter and Sort task.

Here is a portion of the Bookings data table. This example uses the SUBSTR function in the Query Builder to select rows where the CustomerID starts with the letters “DE.” To create a query, click the data icon in the Project Tree or Process Flow and select Tasks ▸ Data ▸ Query Builder from the menu bar. This opens the Query Builder with the Select Data tab on top. Select the columns that you want in the query result. Then click the Filter Data tab. For this example, select all columns.

| Office | CustomerID | Tour | Travelers | Deposit | DepartDate |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Portland | SL26 | SH43 | 10 | 425 | 06JUL2011 |
| 2 | Portland | DE27 | PS27 | 6 | 75 | 11JUL2011 |
| 3 | Portland | SL34 | FJ12 | 4 | 200 | 13JUL2011 |
| 4 | Portland | DJ33 | SH43 | 4 | 150 | 23JUL2011 |
| 5 | Portland | DU12 | SH43 | 2 | 75 | 23JUL2011 |
| 6 | Portland | DE31 | FJ12 | 3 | 175 | 25JUL2011 |
| 7 | Portland | WJ48 | FJ12 | 2 | 100 | 25JUL2011 |
| 8 | Durand | NC17 | DC79 | 2 | 98 | 26JUL2011 |

# Opening the advanced filter window

On the Filter Data tab of the Query Builder window, click the New Filter icon 🕁 to open the New Filter wizard.

![](bbox=[0.39, 0.38, 0.85, 0.65])

The New Filter wizard has up to five windows depending on which type of filter you select. In the first window, select Advanced Filter and click Next. (In the Filter and Sort task, click the Advanced Edit button on the Filter tab.)

![](bbox=[0.65, 0.65, 0.85, 0.79])