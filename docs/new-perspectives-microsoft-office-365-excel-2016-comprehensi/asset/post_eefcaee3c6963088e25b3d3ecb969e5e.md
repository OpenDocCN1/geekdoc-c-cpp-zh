
## Figure 9-12 Series dialog box for interpolation

![](img/bfb362756a85d7209eea121a5a434438_586_0.png)

- fills the series within the same row
- applies a trend to interpolate the values between the starting and ending values
- fills the series by a constant amount
- fills the series by a constant percentage

7. Click the OK button. The values inserted in the range C8:E8 show the company's projected revenue based on a linear trend. See Figure 9-13.

## Figure 9-13 Linear trend values

![](img/bfb362756a85d7209eea121a5a434438_586_1.png)

- revenue increases by $250,000 per year
- interpolated values

The linear trend projects an increase in the company's revenue of $250,000 per year. Next, you'll fill in the revenue values in Year 2 through Year 4 assuming a growth trend. To interpolate the growth trend correctly, you first must remove the Year 2 through Year 4 values, leaving those cells blank.

## To project future revenue assuming a growth trend:

Be sure the middle cells in the range are blank so you can interpolate new values.

1. On the Quick Access Toolbar, click the Undo button to remove the interpolated values under the linear trend model.
2. On the Home tab, in the Editing group, click the Fill button, and then click Series to open the Series dialog box.
3. In the Type section, click the Growth option button, and then click the Trend check box to select it, applying a growth trend to the interpolated values.
4. Click OK. The Year 1 through Year 5 revenue projections are now based on a growth trend. See Figure 9-14.

## Figure 9-14 Growth trend values

![](img/bfb362756a85d7209eea121a5a434438_587_0.png)

In a growth trend, the values change by a constant percentage each year. You can determine the percent change by dividing one year's revenue value by the previous year's revenue. For the projected QR Shopper revenue, the values grow at a constant rate of about 22.5 percent per year. The largest revenue increase occurs at the end of the five-year period. For example, revenue grows by $179,796 from Year 1 to Year 2, but by $330,306 from Year 4 to Year 5.

## Calculating the Cost of Goods Sold

The next part of the income statement displays the cost of sales, also known as the cost of goods sold. QR Shopper needs to purchase the raw material to create the cart scanners, and it also must invest time into the development and upgrade of the software to match changing market conditions. Ryan has estimated for every dollar of software revenue, the company will need to spend 13 cents on research and development and 22 cents on sales and marketing. As the company's revenue increases, these costs will also increase. The difference between the company's sales revenue and the cost of goods sold is the company's gross profit. Ryan wants you to project the cost of goods sold and the company's gross profit for each of the next five years using the estimates he's provided you.

- To project the cost of goods sold and the gross profit:
1. In cell F3, enter 22% as the percent cost of sales and marketing.
2. In cell F4, enter 13% as the percent cost of research and development.
3. In cell B9, enter the formula =B8*$F$3 to multiply the Year 1 revenue by the cost of goods sold percentage for sales and marketing. Excel returns a value of 176,000, which is the estimated cost of sales and marketing for Year 1.
4. In cell B10, enter the formula =B8*$F$4. Excel returns a value of 104,000, which is the estimated cost of research and development in Year 1.
5. In cell B11, enter the formula =B8-(B9+B10). Excel returns a value of 520,000, which is the estimated gross profit in Year 1.

6. Copy the formulas in the range B9:B11 to the range C9:F11 to calculate the cost of goods sold and the gross profit for Year 2 through Year 5. See Figure 9-15.

## Figure 9-15 Cost of goods sold and gross profit

![](img/bfb362756a85d7209eea121a5a434438_588_0.png)

Based on these calculations, the company's gross profit is projected to increase from $520,000 in Year 1 to $1,170,000 in Year 5.

## Interpolating and Extrapolating a Series

- To interpolate a series of values between starting and ending values:
  - Select the range with the first cell containing the starting value, blank cells for middle values, and the last cell containing the ending value.
  - On the Home tab, in the Editing group, click the Fill button, and then click Series.
  - Select whether the series is organized in rows or columns, select the type of series to interpolate, and then check the Trend check box.
  - Click the OK button.

- To extrapolate a series from a starting value:
  - Select a range with the first cell containing the starting value followed by blank cells to store the extrapolated values.
  - On the Home tab, in the Editing group, click the Fill button, and then click Series.
  - Select whether the series is organized in rows or columns, select the type of series to extrapolate, and then enter the step value in the Step value box.
  - Click the OK button.

The next section of the income statement contains the projected general expenses for the company. These expenses are not directly related to production. For example, the company must purchase insurance, provide for general maintenance, and pay for office space, regardless of the number of products it sells. Add the Year 1 general expenses to the Income Statement worksheet.

## To enter the Year 1 expenses:

1. In the range B14:B19, enter the following general expense values: 360,000 in cell B14 for payroll, 50,000 in cell B15 for utilities, 25,000 in cell B16 for licensing, 45,000 in cell B17 for occupancy costs, 20,000 in cell B18 for insurance, and 15,000 in cell B19 for miscellaneous expenses.

2. Click cell B20. You will use the SUM function to calculate the total estimated general expenses entered in the range B14:B19.

3. On the Home tab, in the Editing group, click the AutoSum button, and then press the Enter key. The value 515,000 appears in cell B20, indicating that the general expenses for the first year will be more than $500,000.

Next, you'll project these initial expenses over the next four years. To do that, you'll extrapolate a trend from the Year 1 values.

## Extrapolating from a Series of Values

Extrapolation differs from interpolation in that only a starting value is provided; the succeeding values are estimated by assuming that the values follow a trend. As with interpolation, Excel can extrapolate a data series based on either a linear trend or a growth trend. With a linear trend, the data values are assumed to change by a constant amount. With a growth trend, they are assumed to change by a constant percentage. To extrapolate a data series, you must provide a step value representing the amount by which each value is changed as the series is extended. You do not have to specify a stopping value.

Ryan estimates that the company's payroll will increase by 13 percent per year. The other costs will increase by 5 percent per year. These percent increases are equivalent to multiplying each year's expenses by 1.13 and 1.05, respectively. Rather than writing this formula into the worksheet, you'll extrapolate the expenses using the Fill command.

## To extrapolate the Year 1 expenses:

1. Select the range B14:F14 containing the cells in which the Year 1 through Year 5 payroll values will be entered.

2. On the Home tab, in the Editing group, click the Fill button, and then click Series. The Series dialog box opens.

3. Click the Growth option button, and then type 1.13 in the Step value box. See Figure 9-16.

## Figure 9-16 Series dialog box for extrapolating a series

![](img/bfb362756a85d7209eea121a5a434438_590_0.png)

4. Click the OK button. The payroll expenses are extrapolated into Year 2 through Year 5, culminating in a Year 5 payroll of $586,970.

Next, you will extrapolate the other general expenses assuming a growth rate of 5 percent.

5. Select the range B15:F19. Do not select the row containing the total general expenses.

6. In the Editing group, click the Fill button, and then click Series to reopen the Series dialog box.

7. Click the Growth option button, and then type 1.05 in the Step value box to increase the expenses by 5 percent per year.

**TIP**

To extrapolate a decreasing trend, use a negative step value for a linear trend, and use a step value between 0 and 1 for a growth trend.

8. Click the OK button. The expense values from Year 1 are extrapolated into the Year 2 through Year 5 columns. For example, the expense for utilities increases to $60,775 in Year 5.

9. Copy the formula in cell B20 to the range C20:F20 to calculate the total general expenses for the company for each of the five years.

The calculations show that the projected general expenses will rise from $515,000 in Year 1 to $775,374 by the end of year 5. Next, you want to calculate the company’s earnings during each of the next five years. The initial earnings estimate is equal to the company’s gross profit minus the total general expenses.

## To calculate the company’s initial earnings:

1. In cell B23, enter the formula =B11-B20 to subtract the total general expenses from the gross profit for Year 1. The estimate of earnings for the first year is $5,000.

2. Copy the formula in cell B23 to the range C23:F23 to project yearly earnings through Year 5. See Figure 9-17.
