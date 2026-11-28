The terms in the formula are as follows:

+   - P is the **present value**, or the amount that you need to deposit today.
+   - F is the **future value** that you want in the account (in this case, $10,000).
+   - r is the **annual interest rate** (expressed in decimal form, such as .042).
+   - n is the **number of years** that you plan to let the money sit in the account.

Write a program with a function named `presentValue` that performs this calculation. The function should accept the future value, annual interest rate, and number of years as arguments. It should return the present value, which is the amount that you need to deposit today. Demonstrate the function in a program that lets the user experiment with different values for the formula’s terms.

# 11. Stock Profit

The profit from the sale of a stock can be calculated as follows:

Profit = ((NS × SP) – SC) – ((NS × PP) + PC)

where NS is the number of shares, SP is the sale price per share, SC is the sale commission paid, PP is the purchase price per share, and PC is the purchase commission paid. If the calculation yields a positive value, then the sale of the stock resulted in a profit. If the calculation yields a negative number, then the sale resulted in a loss.

Write a function that accepts as arguments the number of shares, the purchase price per share, the purchase commission paid, the sale price per share, and the sale commission paid. The function should return the profit (or loss) from the sale of stock.

Demonstrate the function in a program that asks the user to enter the necessary data and displays the amount of the profit or loss.

# 12. Multiple Stock Sales

Use the function that you wrote for Programming Challenge 11 (Stock Profit) in a program that calculates the total profit or loss from the sale of multiple stocks. The program should ask the user for the number of stock sales, and the necessary data for each stock sale. It should accumulate the profit or loss for each stock sale and then display the total.

# 13. Order Status

The Middletown Wholesale Copper Wire Company sells spools of copper wiring for $100 each and ships them for $10 apiece. Write a program that displays the status of an order. It should use two functions. The first function asks for the following data and stores the input values in reference parameters.

+   - The number of spools ordered.
+   - The number of spools in stock.
+   - Any special shipping and handling charges (above the regular $10 rate).

The second function receives as arguments any values needed to compute and display the following information:

+   - The number of ordered spools ready to ship from current stock.
+   - The number of ordered spools on backorder (if the number ordered is greater than what is in stock).