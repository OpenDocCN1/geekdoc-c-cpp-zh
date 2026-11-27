There are two examples presented in Figure 6.2. The first allows for variable incomes and interest rates in each period, whereas the second has a fixed income (PMT) and interest rate. In each example, it is assumed that the income is accrued at the beginning of the individual period and the interest is accrued at the end. Also, in each case, the future value is computed based on the number of periods remaining, which varies with each income amount.

The second example in Figure 6.2 is common, and Excel provides a built-in FV function to implement the calculation. This is based on the formula

$$FV = PMT \frac{(1+i)^n - 1}{i}$$ (6.4)

For Equation 6.4, you will encounter the description and terminology “the future value of an annuity assuming a given discount rate.” The syntax for the Excel formula is

```
FV(i,n,pmt,[pv],[type])
```

+   where
+   - i: interest rate as a fraction
+   - n: number of periods
+   - pmt: payment or income (as a negative amount) per period
+   - [pv]: initial present value, can be zero
+   - [type]: pmt occurs at end (type = 0, default) or beginning (type = 1) of the period

In Figure 6.3, this formula is implemented to yield the same result as that calculated with the table of formulas. Notice that the income amount is negated, and the type is set to 1.

Another common application of financial calculations is the amortization table. It represents the payments made on an initial loan balance that leads to a zero balance at the end of the term. Figure 6.4 illustrates a typical table in its initial form. A payment of $1,000 has been estimated, and you will note that the ending balance after 60 periods (5 years) is not zero.

We can use Goal Seek to adjust a PMT value to drive the final balance to zero. Figure 6.5 shows how this is done. A payment of $1,160 is determined. The amortization table is useful because it shows the entire profile of the loan term. One can make a plot, for example, of the declining balance versus payment number. It is also simple to compute the total amount and interest paid. In this case, those values are $69,598 and $9,598, respectively.

| Total FV | $24,608 |
| | $24,608 | =FV(1,5,K1,0,1] |

FIGURE 6.3 Implementing Excel's FV function.