# Review Assignments

Data File needed for the Review Assignments: Business.xlsx

Ryan has some new figures for the business plan for QR Shopper. He has received slightly better conditions on the business loan, which means that the company needs less money from investors to fund the company. He has also modified the depreciation schedule for the business’s tangible assets. Ryan wants you to make the necessary changes in the workbook to calculate the company’s financial data for the next five years. Complete the following:

+   1. Open the Business workbook located in the Excel9 > Review folder included with your Data Files, and then save the workbook as Business Plan in the location specified by your instructor.

+   2. In the Documentation worksheet, enter your name and the date.

+   3. In the Loan Scenarios worksheet, in cell B4, enter the 4.85% annual interest rate that the company has secured for a business loan.

+   4. Calculate the following possible loan scenarios:
+   a. In row 7, for a $425,000 business loan that is repaid in 10 years at a 4.85 percent interest rate with quarterly payments, use the PMT function in cell I7 to calculate the quarterly payments.
+   b. In row 8, for a $425,000 loan at a 4.85 percent interest rate with quarterly payments of $10,000 made over 10 years, use the FV function in cell J8 to calculate the principal at the end of 10 years.
+   c. In row 9, for a $425,000 loan at a 4.85 percent interest rate that is completely repaid with quarterly payments of $10,000, use the NPER function in cell F9 to calculate the number of quarterly payment periods and then in cell D9, calculate the number of years required to repay the loan.
+   d. In row 10, for quarterly payments of $12,000 for 10 years at a 4.85 percent interest rate, use the PV function in cell B10 to calculate the largest loan the company could completely repay in 10 years.

+   5. In the Startup Plan worksheet, in cell B25, enter 425,000 as the size of the loan that QR Shopper will take out to fund the startup costs of the business.

+   6. In the Amortization Schedule worksheet, in the range A5:F5, enter the conditions for a $425,000 loan at a 4.85 percent interest rate with quarterly payments to be repaid in 10 years. Reference the loan value from cell B25 in the Startup Plan worksheet. In cell G5, use the PMT function to calculate the amount of the quarterly payments required to repay the loan.

+   7. In the range C9:F48, complete the amortization schedule as follows:
+   a. Use absolute references to the loan conditions in row 5 of the worksheet for your formulas.
+   b. Use the PPMT function to calculate the principal payment for each quarter.
+   c. Use the IPMT function to calculate the interest payment for each quarter.
+   d. Reduce the principal owed for each new quarter by the amount paid in the previous quarter.
+   e. Verify that the loan is completely repaid by displaying the value of the remaining principal in cell C49.

+   8. Calculate the cumulative interest and principal payments per year as follows:
+   a. In the range B5:F55, use the CUMIPRINC function to calculate the cumulative principal payments in each of the first five years of the loan. Include absolute references to the loan conditions in row 5 as part of your calculations.
+   b. In the range B56:F56, use the CUMIPMT function to calculate the cumulative interest payments in each of the first five years of the loan.
+   c. In cells G55 and G56, calculate the total principal payments and interest payments in the first five years of the loan.
+   d. In the range B57:F57, calculate the remaining principal at the end of each of the first five years of the loan.

+   9. In the Profit and Loss worksheet, in the range C8:E8, project the company’s income and expenses for the next five years by interpolating the Year 2 through Year 4 revenue assuming a growth trend.