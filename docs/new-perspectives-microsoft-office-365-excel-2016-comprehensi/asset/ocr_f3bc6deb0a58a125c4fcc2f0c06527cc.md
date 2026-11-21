where rate is the rate of return, and value1, value2, value3, and so on are the values of future payments from the investment. The NPV function assumes payments occur at the end of each payment period and the payment periods are evenly spaced. For example, to calculate the present value of a three-year investment that pays $100 at the end of the first year, $200 at the end of the second year, and $500 at the end of the third year with a 6 percent annual rate of return, you would use the NPV function

```
NPV(6%, 100, 200, 500)
```

which returns a value of $692.15, indicating that the $800 paid out by the investment according to the three-year schedule is equal to receiving $692.15 today.

Unlike the PV function, which returns a negative value for the investment's present value, the NPV function returns a positive value. This occurs because the NPV function returns a cash flow value that indicates how much you need to invest now (a negative cash flow) to receive money later (a positive cash flow); whereas the NPV function calculates the value of those payments in today's dollars based on your chosen rate of return.

You can receive surprising results when you take into account the time value of money. Consider an investment that has a 6 percent rate of return with these transactions: Year 1—investor receives $250; Year 2—investor receives $150; Year 3—investor receives $100; Year 4—investor pays $150; and Year 5—investor pays $400.

At first glance, this seems to be a bad investment. The investor receives a total of $500 in the first three years but spends $550 in the last two years, yielding an apparent net loss of $50. However, that analysis doesn't take into account the time value of money. When the present value of this transaction is calculated using the NPV function

```
NPV(6%, 250, 150, 100, -150, -400)
```

the value of the investment in current dollars is equal to $35.59, a positive result. The investment is actually profitable because the investor receives the money early and pays it back later using dollars of lesser value.

# Choosing a Rate of Return

Determining whether an investment is profitable is based on the assumed rate of return. Choosing an appropriate rate of return is related to the concept of risk—the possibility that the entire transaction will fail, resulting in a loss of the initial investment. Investments with higher risks generally should have higher rates of return. If an investor places $200,000 in a simple bank account (a low-risk venture), he or she would not expect a high rate of return; on the other hand, investing the $200,000 in a startup company is riskier and merits a higher rate of return.

After discussing the issue with financial analysts, Ryan has settled on a 10 percent rate of return, meaning that QR Shopper will return to the investors at least as much as they would get if they had invested $200,000 in an account paying 10 percent annual interest over five years. You'll use that rate of return in the NPV function as you calculate the net present value of the proposed investment in the QR Shopper startup.

+   To calculate the net present value of the investment:
+   1. In cell C25, enter 10.0% as the desired rate of return.
+   2. In cell C26, enter =NPV(C25, B19:B23) to calculate the net present value of the investment based on the rate value in cell C25 and the return paid to the investors for Year 1 through Year 5 in the range B19:B23. The formula returns $202,364, indicating that the present value of the investment is more than $200,000.
+   3. In cell C27, enter =B18+C26 to add the initial investment to the present value of the investment over the next five years. The net present value is $2,364.

Be sure to add the initial cash flow value to the net present value.