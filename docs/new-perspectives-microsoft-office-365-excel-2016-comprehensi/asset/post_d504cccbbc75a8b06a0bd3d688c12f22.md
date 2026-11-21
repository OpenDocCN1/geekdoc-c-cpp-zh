
## Session 9.2 Quick Check

- 1. The first value in a linear trend is 50 and the fifth value is 475. What are the values of the second, third, and fourth items?

- 2. The first value in a growth trend is 50 and the fifth value is 475. What are the values of the second, third, and fourth items?

- 3. By what percent do the values in Question 3 grow?

- 4. The first value in a series is 100. Extrapolate the next four values assuming a linear trend with a step size of 125.

- 5. The first value in a series is 100. Extrapolate the next four values assuming that each value grows by 18 percent over the previous value.

- 6. A new business buys $20,000 worth of computer equipment. If the useful life of the equipment is 10 years with a salvage value of $3,000, provide the formula to determine the depreciation during the first year assuming straight-line depreciation. What is the formula result?

- 7. Provide the value of the asset in Year 1 through Year 5 using the depreciation schedule in Question 6.

- 8. Assume a declining balance depreciation for the computer equipment described in Question 6, and provide the formula and result to determine the depreciation in the first year.

- 9. Provide the value of the asset in Year 1 through Year 5 using the declining balance depreciation schedule in Question 8.

## Session 9.3 Visual Overview:

| | A | B | C | D |
|---|---|---|---|---|
| 16 | Return on the Investment | | | |
| 17 | | Payments | Net Cash Flow | |
| 18 | Startup | $ (200,000) | $ (200,000) | |
| 19 | Year 1 | 45,000 | $ (155,000) | |
| 20 | Year 2 | 45,000 | $ (110,000) | |
| 21 | Year 3 | 53,000 | $ (57,000) | |
| 22 | Year 4 | 60,000 | $ 3,000 | |
| 23 | Year 5 | 70,000 | $ 73,000 | |
| 25 | Desired Rate of Return | | 10.0% | |
| 26 | Present Value (NPV) | | $202,364 | |
| 27 | Net Present Value | | 2,364 | |
| 28 | Internal Rate of Return (IRR) | | 10.43% | |

The payback period is the length of time before an investment recovers its initial cost, which occurs when the values change from negative to positive.

The rate of return (or discount rate) is an interest rate that compares the value of current dollars to future dollars from a series of cash flows.

The net present value is the difference between the present value of an investment and the initial expenditure on that investment.

The internal rate of return is the return rate for a series of future cash flows that will result in a net present value of 0.

The NPV function calculates the present value of a series of future cash flows.

```
=NPV(C25,B19:B23)
=B18+C26
=IRR(B18:B23)
```

## NPV and IRR Functions and Auditing

The Formula Auditing group includes commands to fix formula errors and trace formulas to their roots.

The RATE function calculates the per-period interest rate required to repay a loan or reach an investment goal.

Tracer arrows identify precedent cells, which supply data values to the active cell, and dependent cells, which depend on the value in the active cell for their result.

Red tracer arrows indicate an error in the value being received from the precedent cell or passed to the dependent cell.

The IRR function calculates the internal rate of return for an investment.

| Item | Value |
| :--- | :--- |
| Investment (PV) | $ (200,000) |
| Yearly Payments (PMT) | 45,000 |
| Payments (NPER) | 5 |
| Interest Rate (RATE) | 4.06% |
| Total Income | 45,000 |
| Accounting | 10,000 |
| Advertising | 14,000 |
| Insurance | 9,000 |
| Total Expenses | #NAME? |
| Earnings | #NAME? |

## Calculating Interest Rates with the RATE Function

When you evaluated potential loans in the first session, you may have noticed that the pmt, fv, nper, and pv arguments are matched by the Excel functions PMT, FV, NPER, and PV. The rate argument also has a matching RATE function that calculates the interest rate based on the values of the other financial arguments. The RATE function is used primarily to calculate the return from investments when given the pv, fv, pmt, and nper values. The syntax of the RATE function is

```
RATE(nper, pmt, pv, [fv], [type], [guess])
```

where nper is the number of payments, pmt is the amount of each payment, pv is the loan or investment's present value, fv is the future value, and type defines when the payments are made. The optional guess argument is used when the RATE function cannot calculate the interest rate and needs an initial guess to arrive at a solution.

For example, if you invest $14,000 in a company and then receive $150 per month for the next 10 years (or 120 months) for a total of $18,000, you can calculate the interest rate from that investment using the function

```
RATE(120, 150, -14000)
```

> Always multiply the RATE function results by the number of payments per year. For monthly payments, multiply the rate value by 12.

which returns an interest rate of 0.43 percent per month or 5.2 percent annually. Note that the pmt value is positive because this is an investment and the payments are coming to you (positive cash flow), but the present value -14,000 is negative because it represents money spent investing in the company (negative cash flow). The future value is 0 by default because once the investment has been completely paid out, there are no funds left for the investor.

With loans, the positive and negative signs of the pmt and pv values are switched. For example, if you can borrow $14,000 and repay it by making payments of $150 per month over the next 10 years, you can calculate the monthly interest rate using the function

```
RATE(120, -150, 14000)
```

which again returns 0.43 percent per month or 5.2 percent annually. Notice that the payment value is negative and the present value is positive.

Not every combination of payments and present value will result in a viable interest rate. For example, if you try to calculate the interest rate for a $14,000 loan that is repaid with payments of $100 per month for 120 months, the function

```
RATE(120, -100, 14000)
```

returns an interest rate of -0.25 percent per month or -3.0 percent annually. The interest rate is negative because you cannot repay a $14,000 loan within 10 years by paying only $100 per month. The total payments would amount to only $12,000.

QR Shopper needs another $200,000 in startup capital before it can be launched. Ryan is considering repaying the investors $45,000 per year for the first five years of the company's operation for a total return of $225,000. He wants to know the annual interest rate that this repayment schedule would represent. You will use the RATE function to find out.

### To calculate the interest rate of the investment:

- 1. If you took a break after the previous session, make sure the QR Shopper workbook is open.
- 2. Go to the Startup worksheet, and then in cell B31, enter 200,000 as the amount contributed by investors.
- 3. Go to the **Investment Analysis** worksheet, which you'll use to analyze the value of investing in QR Shopper.
- 4. In cell B6, type = (an equal sign followed by a minus sign), go to the **Startup** worksheet, click cell B31, and then press the **Enter** key. The formula =-Startup!B31 is entered in the cell.

The formula displays the negative value $200,000 in the cell. You want to use a negative value because you are examining this investment from the point of view of the investors, who are making an initial payment of $200,000 to the company (a negative cash flow).

- 5. In cell B7, enter 45,000 as the annual payment. The value is positive because this money is being repaid to the investors each year (a positive cash flow from their point of view).

- 6. In cell B8, enter 5 as the total number of payments made to the investors.

- 7. In cell B9, enter the formula =RATE(B8, B7, B6) to calculate the interest rate of this repayment schedule based on the number of payments in cell B8, the size of each payment in cell B7, and the present value of the investment in cell B6. See Figure 9-23.

### Figure 9-23 Interest rate of the investment

![](img/bfb362756a85d7209eea121a5a434438_603_0.png)

Based on your calculations, the annual interest rate to the investors for this repayment schedule is 4.06 percent. Another way to view this value is that investors could achieve the same return by placing the $200,000 in savings account or fund that pays 4.06 percent annual interest.

### Viewing the Payback Period of an Investment

One simple measure of the return from an investment is the payback period, which is the length of time required for an investment to recover its initial cost. For example, a $400,000 investment that returns $25,000 per year would take 16 years to repay the initial cost of the investment.
