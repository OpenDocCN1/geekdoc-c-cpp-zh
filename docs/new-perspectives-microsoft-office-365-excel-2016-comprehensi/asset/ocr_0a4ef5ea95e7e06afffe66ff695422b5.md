accept the formula and will provide a suggestion for how to rewrite the formula so the number of opening and closing parentheses does match. Jane wants you to analyze the corn yield history at Wingait Farm. You'll use the COUNT function to tally the number of years in the historical sample and then use the AVERAGE function to calculate the average yield during those years. Because Jane didn't need the exact corn yield values, you'll use the ROUND function to round that calculated average to the nearest integer.

# To analyze the corn yield history:

+   1. Click cell B6. You want to enter the nested function in this cell.
+   2. Type =ROUND( to begin the formula with the ROUND function.
+   3. Type AVERAGE(E:E) to enter the AVERAGE function as the first argument of the ROUND function.
+   4. Type , (a comma) to separate the first and second arguments.
+   5. Type 0) to specify the number of decimal places to include in the results. In this case, Jane doesn't want to include any decimal places.
+   6. Press the Enter key. The nested functions first calculate the average value of the numbers in column E and then round that number to the nearest integer. The formula returns 170, which is the average annual yield of Wingait Farm in bushels per acre rounded to the nearest integer. See Figure 3-7.

# Figure 3-7 Nested functions calculate the average annual yield

![](bbox=[0.245, 0.495, 0.875, 0.835])

Based on values from 22 seasons of data, Jane expects her farm to yield 170 bushels of corn per acre each year. Note that in 2006, no data on corn yield was available. Excel ignores nonnumeric data and blank cells when calculating statistical functions such as COUNT and AVERAGE. So, the count and average values in cells B5 and B6 represent only those