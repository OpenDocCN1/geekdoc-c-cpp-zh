# # Calculating Interest Rates with the RATE Function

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

which returns an interest rate of 0.43 percent per month or 5.2 percent annually. Note that the pmt value is positive because this is an investment and the payments are coming to you (positive cash flow), but the present value –14,000 is negative because it represents money spent investing in the company (negative cash flow). The future value is 0 by default because once the investment has been completely paid out, there are no funds left for the investor.

With loans, the positive and negative signs of the pmt and pv values are switched. For example, if you can borrow $14,000 and repay it by making payments of $150 per month over the next 10 years, you can calculate the monthly interest rate using the function

```
RATE(120, -150, 14000)
```

which again returns 0.43 percent per month or 5.2 percent annually. Notice that the payment value is negative and the present value is positive.

Not every combination of payments and present value will result in a viable interest rate. For example, if you try to calculate the interest rate for a $14,000 loan that is repaid with payments of $100 per month for 120 months, the function

```
RATE(120, -100, 14000)
```

returns an interest rate of –0.25 percent per month or –3.0 percent annually. The interest rate is negative because you cannot repay a $14,000 loan within 10 years by paying only $100 per month. The total payments would amount to only $12,000.

QR Shopper needs another $200,000 in startup capital before it can be launched. Ryan is considering repaying the investors $45,000 per year for the first five years of the company's operation for a total return of $225,000. He wants to know the annual interest rate that this repayment schedule would represent. You will use the RATE function to find out.

# To calculate the interest rate of the investment:

+   1. If you took a break after the previous session, make sure the QR Shopper workbook is open.
+   2. Go to the Startup worksheet, and then in cell B31, enter 200,000 as the amount contributed by investors.