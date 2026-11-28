```
Enter today's sales for store 1: 1000[Enter]
Enter today's sales for store 2: 1200[Enter]
Enter today's sales for store 3: 900[Enter]

DAILY SALES
(each * = $100)
Store 1: **********
Store 2: ****************
Store 3: **********
```

# 23. Savings Account Balance

Write a program that calculates the balance of a savings account at the end of a three-month period. It should ask the user for the starting balance and the annual interest rate. A loop should then iterate once for every month in the period, performing the following steps:

+   A) Ask the user for the total amount deposited into the account during that month and add it to the balance. Do not accept negative numbers.
+   B) Ask the user for the total amount withdrawn from the account during that month and subtract it from the balance. Do not accept negative numbers or numbers greater than the balance after the deposits for the month have been added in.
+   C) Calculate the interest for that month. The monthly interest rate is the annual interest rate divided by 12. Multiply the monthly interest rate by the average of that month’s starting and ending balance to get the interest amount for the month. This amount should be added to the balance.

After the last iteration, the program should display a report that includes the following information:

+   • starting balance at the beginning of the three-month period
+   • total deposits made during the three months
+   • total withdrawals made during the three months
+   • total interest posted to the account during the three months
+   • final balance

# 24. Using Files—Total and Average Rainfall

Write a program that reads in from a file a starting month name, an ending month name, and then the monthly rainfall for each month during that period. As it does this, it should sum the rainfall amounts and then report the total rainfall and average rainfall for the period. For example, the output might look like this:

During the months of March–June the total rainfall was 7.32 inches and the average monthly rainfall was 1.83 inches.

Data for the program can be found in the Rainfall.txt file.

Hint: After reading in the month names, you will need to read in rain amounts until the EOF is reached, and count how many pieces of rain data you read in.