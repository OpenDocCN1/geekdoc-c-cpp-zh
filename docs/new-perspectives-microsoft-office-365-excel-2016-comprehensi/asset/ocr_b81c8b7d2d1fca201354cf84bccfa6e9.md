+   7. In the range B11:F11, use the MEDIAN function to calculate the midpoint of each of the student scores.

+   8. In the range B12:F12, calculate the maximum values for each of the student scores.

+   Explore 9. In cell P3, use the SUMPRODUCT function to calculate the weighted average of the scores for the first student in the list. Use an absolute reference to the range B8:F8 for the array1 argument, and use the relative reference to the student scores in the range K3:O3 for the array2 argument.

+   Explore 10. In cell Q3, use the RANK function to calculate the first student's rank in class. Use cell P3 for the number argument and column P for the ref argument. You do not to specify a value for the order argument.

+   11. Calculate the weighted average and ranks for all of the students by using AutoFill to copy the formulas in the range P3:Q3 to the range P3:Q68.

+   12. In cell B15, enter the student ID 602-1-99 for Lawrence Fujita.

+   13. In cell B16, use the VLOOKUP function with the student ID from cell B15 to look up the first name of the student matching that ID. Use the range H:Q as the reference to the lookup table, and retrieve the third column from the table.

+   14. In the range B17:B24, use lookup functions to retrieve the other data for the student ID entered in cell B15.

+   15. Test the VLOOKUP function by adding other student IDs in cell B15 to confirm that you can retrieve the record for any student in class based on his or her student ID.

+   16. Manuel Harmon was not able to take the final exam because of a family crisis. Daivi is scheduling a makeup exam for him. A weighted average of 92.0 will give Manuel an A for the course. Use Goal Seek to determine what grade he would need on the final to get an A for the course.

+   17. Save and close the workbook.

# Case Problem 4

# Data File needed for this Case Problem: Cairn.xlsx

Cairn Camping Supplies Diane Cho is the owner of Cairn Camping Supplies, a small camping store she runs out of her home in Fort Smith, Arkansas. To help her manage her inventory and orders, she wants to develop an Excel worksheet for recording orders. The worksheet needs to calculate the cost of each order, including the cost of shipping and sales tax. Shipping costs vary based on whether the customer wants to use standard, three-day, two-day, or overnight shipping. Diane will also offer free shipping for orders that are more than $250. The shipping form worksheet will use lookup functions so that Diane can enter each product's ID code and have the name and price of the product automatically entered into the form. To keep the worksheet clean without distracting error values when no input values have been entered, you'll use IF functions to test whether the user has entered the required value first before applying a formula. Complete the following:

+   1. Open the Cairn workbook located in the Excel3 > Case4 folder, and then save the workbook as Cairn Camping in the location specified by your instructor.

+   2. In the Documentation worksheet, enter your name in cell B3 and the date in cell B4.

+   3. In the Order Form worksheet, enter the following sample order data: Customer Dixie Kaufmann; Order Number 381; Order Date 4/5/2018; Street 414 Topeak Lane; City Fort Smith; State AK; ZIP 72914; Phone (479) 555-2081; and Delivery Type 3 Day.

+   Explore 4. In cell B17, calculate the number of delivery days for the order. Insert an IF function that first tests whether the value in cell B16 is equal to an empty text string (""). If it is, return an empty text string; otherwise, apply a lookup function to retrieve the lookup value from the table in the range F5:H8 using the value of cell B16 as the lookup value.