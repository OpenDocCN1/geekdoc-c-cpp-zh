
- 15. Create an area chart of the range D5:D32, J5:J32 to show the cumulative profit of the quarry, showing the year in which the initial investment is paid back. Format the chart to make it easier to read, and then resize the chart to cover the range K5:P20.

- 16. In cell B13, calculate the total income from the quarry by adding all of the values in column E. In cell B14, calculate the total cost of the quarry by adding all of the values in columns F and G. Note that by the raw totals, the quarry appears to lose money over its history.

- Explore 17. Do the following to calculate the rate of return from the quarry:
  - a. In cell A17, enter 1.0% as your guess for the rate of return. In cell B17, calculate the internal rate of return using the profit values in column H and your guess in cell A17.
  - b. In cell A18, enter 10.0% as your guess for the rate of return. In cell B18, calculate the internal rate of return using the cash flow values in column H and your guess in cell A18.

- Explore 18. When a cash flow switches from positive to negative several times during its history, more than one internal rate of return is possible. To see how this is possible, you will do the following to calculate the net present value for different possible discount rates:
  - a. In the range A21:A39, enter the discount rates from 1% to 10% in steps of 0.5%.
  - b. In the range B21:B39, add the value of cell F6 to the present value of the cash flows in the H7:H32 range using the NPV function with the corresponding discount rate in column A. Create a line chart of the values in the range A20:B39, using the percentages in the range A21:A39 as category levels. Format the chart to make it easier to read.

- 19. Create a line chart of the values in the range A20:B39, using the percentages in the range A21:A39 as category levels. Format the chart to make it easier to read.

- 20. Resize the chart to cover the range K22:P39. The net present value crosses the x-axis twice, resulting in two possible internal rates of return depending on the initial guess of the rate of return.

- 21. Save the workbook, and then close it.

## Case Problem 4

Data File needed for this Case Problem: Canyon.xlsx

Canyon Properties Katherine Boniver owns and operates Canyon Properties, a real estate company in Flagstaff, Arizona. Katherine is examining the financial details involved with purchasing a vacation home in the city. Canyon Properties will retain the home for 10 years, receiving yearly income from rentals that will cover the expenses and will eventually repay the cost of the initial investment. Her assistant created a workbook to perform the initial financial analysis, but the workbook contains several errors. You will locate and fix the errors and complete the workbook. Complete the following:

- 1. Open the Canyon workbook located in the Excel9 > Case4 folder included with your Data Files, and then save the workbook as Canyon Properties in the location specified by your instructor.

- 2. In the Documentation worksheet, enter your name and the date.

- Troubleshoot 3. A #REF! error value appears through the workbook. In the Financial Statements worksheet, starting from cell L11, trace the error back to its source and correct it.

- Troubleshoot 4. Starting from cell K11 on the Depreciation worksheet, trace the second error back to its source and correct it. Verify that there are no error values left in the workbook.

- 5. In the Home Info worksheet, enter the following initial conditions for the vacation home:
  - a. In cell B5, enter 10 as the number of years that company will hold the property.
  - b. In cell B6, enter 3.70% as the annual inflation rate.
  - c. In cell B7, enter 21.0% as the property tax rate the company will have to pay each year.
  - d. In cell B8, enter 29.50% as the tax rate the company will have to pay on the income it generates from renting the home.
  - e. In cell B9, enter 38.30% as the tax rate the company will have to pay upon selling the vacation home in 10 years.

- 6. In cell B12, use the FV function to calculate the future value of the home, given the annual inflation rate in cell B6, the number of years the home will be owned in cell B5, and the present value of the home in cell B4 (use 0 for the payment value in the function). Change the sign of the future value so it appears as a positive number.

- 7. In cell B13, show the depreciated value of the vacation home in Year 10, using the value Katherine has already calculated in cell K11 of the Depreciation worksheet.

- 8. The taxable gain on the property is the difference between its Year 10 future value in cell B12 and its depreciated value in cell B13. In cell B14, calculate the value of the taxable gain.

- 9. In cell B15, calculate the resale tax based on the tax rate on the sale applied to the taxable gain.

- 10. In the Financial Statements worksheet, complete the worksheet to project the income and expenses from the vacation home for each of the next 10 years by doing the following:
  - a. In cell C6, enter $36,000 as the Year 1 rental income from the property.
  - b. In range D6:I6, extrapolate the Year 2 income through Year 10 assuming a growth rate of 4 percent per year.
  - c. In the range C8:C10, enter 1,200 for the Year 1 property taxes, 3,200 for the Year 1 maintenance costs, and 2,500 for the Year 1 miscellaneous costs.
  - d. In the range D8:I10, extrapolate the Year 2 property taxes, maintenance costs, and miscellaneous costs through Year 10 assuming a growth rate of 3.5 percent per year.
  - e. In the range C12:L12, calculate the total expenses for each year by summing the property taxes, maintenance costs, miscellaneous expenses, and depreciation for Year 1 through Year 10.
  - f. In the range C13:L13, calculate the pretax income for each year by subtracting the total expenses from the rental income.
  - g. In the range C15:L15, calculate the income taxes owed by the company each year by multiplying the pretax income by the rental income tax rate. Use an IF function so that if the pretax income is negative, the income tax is 0.
  - h. In the range C16:L16, calculate the after-tax income for each year by subtracting the taxes owed from the pretax income.

- 11. At the end of Year 10, the company will sell the vacation home based on its anticipated future value. Calculate the finances associated with selling the property as follows:
  - a. In cell L18, enter the income from the home sale using the value in cell B12 of the Home Info worksheet.
  - b. In cell L19, enter the taxes owed on the home sale using the value in cell B15 of the Home Info worksheet.
  - c. In cell L20, subtract the taxes owed on the home sale from the home sale income to calculate the net income from the sale of the home.

- 12. In the C22:L22 range, determine the yearly net income by adding the after-tax income to the resale net income (note that only in Year 10 is there resale income).

- 13. Complete the financial statement by calculating the yearly cash flow as follows:
  - a. In Year 0, the company will purchase the vacation home. In cell B24, enter as a negative cash flow the cost of the home using the present value from cell B4 in the Home Info worksheet.
  - b. To calculate the cash flow for each year, add the total net income in row 22 to the depreciation values in row 11 for Year 1 through Year 10.

- 14. In the Home Info worksheet, do the following to analyze the profitability of this investment:
  - a. In cell B18, enter 10.00% as the discount rate that Katherine wants to assume.
  - b. In cell B19, calculate the net present value of the investment, and add the initial expenditure in Year 0 from cell B24 of the Financial Statements worksheet to the net present value of the net cash flow values in the range C24:L24 of the Financial Statements worksheet. Use the assumed discount rate in cell B18.
  - c. In cell B20, calculate the internal rate of return from the investment using the cash flow values in the range B24:L24 of the Financial Statements worksheet.

- 15. Save the workbook, and then close it.
