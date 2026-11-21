# Exercise 4-1 Modify the Invoice Total application

In this exercise, you'll modify the Invoice Total application that's presented in this chapter.

# Open the Invoice Total application

+   1. Open the application that's in the C:\C# 2015\Chapter 04\InvoiceTotal directory. This is the application that's presented in figure 4-16.

# Test the code for the Invoice Total application

+   2. Build and run the application, and enter a valid subtotal to verify that the correct discount is being taken. Then, enter a valid subtotal like 225.50 that will yield a discount amount that has more than two decimal places, and make sure that only two decimal places are displayed for the discount amount and total.

+   3. Enter “$1000” for the subtotal and click the Calculate button. This time, an exception should occur, Visual Studio should enter break mode, and the Exception Assistant should display a message that indicates that the input string was not in a correct format.

+   4. Note the highlighted statement. This shows that the assignment statement can’t convert the string that was entered to the decimal data type. Next, move the mouse pointer over txtSubtotal.Text so you can see the data tip that shows that the current value is $1000. Then, click the Stop Debugging button in the Debug toolbar to end the application.

# Experiment with the code

+   5. Modify the first statement in the btnCalculate_Click method so it uses the Parse method of the Decimal class instead of the ToDecimal method of the Convert class. Then, test the application to verify that it still works the same.

+   6. Round the values that are stored in the discountAmount and invoiceTotal variables to two decimal places, and delete the formatting codes for the statements that convert these variables to strings. Then, test the application to make sure that only two decimal places are displayed for the discount amount and total.

# Save and close the project

+   7. Save the solution and close it.