
- 4. Select cell C26. See Figure 9-25.

Figure 9-25 Payback period of the investment

![](img/bfb362756a85d7209eea121a5a434438_607_0.png)

According to these results, the $200,000 investment is worth $2,364 more than the payout obtained by placing the same amount in a savings account that pays 10 percent annual interest. Of course, that means QR Shopper is as profitable as Ryan claims.

## Understanding Net Present Value and the NPV Function

The financial definition of net present value is the difference between the present value of a series of future cash flows and the current value of the initial investment. One source of confusion for Excel users is that despite its name, the NPV function does not return the net present value of an investment. Instead, it returns the investment's present value based on the returns that the investment will provide in the future.

To calculate the net present value in Excel, the initial cost of the investment must be added to the present value of the returns from the investment using the formula

```
=initial investment + NPV value
```

where initial investment is the initial cost of the investment and NPV value is the value of Excel's NPV function applied to future returns. The initial investment is assumed to have a negative cash flow because that investment is being purchased, and it is assumed to be based on current, not future, dollars.

The exception to this formula occurs when the initial investment also takes place in the future. For example, if the initial investment takes place in one year and the returns occur annually after that, then the NPV function will return the net present value without having to be adjusted because the initial investment is also paid with discounted dollars.

In any financial analysis, it is a good idea to test other values for comparison. You will rerun the analysis using return rates of 5 percent and 12 percent.

- 1. In cell **C25**, change the value to **5%** to decrease the desired rate of return. The net present value in cell C27 increases to $33,666. The investment is about $33,000 more profitable (in current dollars) than what could be achieved by an account bearing 5 percent annual interest.
- 2. Change the value of **C25** to **12%**, increasing the desired rate of return. Now the net present value of the investment declines to -$8,372. Investing in QR Shopper would be less profitable than putting the money in an account bearing 12 percent interest by almost $8,400 in current dollars.
- 3. Change the value of cell **C25** back to **10%**.

At higher rates of return, the net present value of the company investment decreases. That’s not surprising when you realize the company project is being compared with investments that offer high return rates.

## Calculating the Internal Rate of Return

Your analysis of different return rates for the investment in QR Shopper illustrates an important principle: At some rate of return, the net present value of an investment switches from positive (profitable) to negative (unprofitable). Figure 9-26 shows the change in net present value for the QR Shopper investment using different rates of return.

Figure 9-26 Net present value and the internal rate of return

![](img/bfb362756a85d7209eea121a5a434438_608_0.png)

The point at which the net present value of an investment equals 0 is called the internal rate of return (IRR) of the investment. The internal rate of return is another popular measure of the value of an investment because it provides a basis of comparison between investments. Investments with higher internal rates of return are preferred to those with lower IRRs.

## Using the IRR Function

The IRR function calculates the internal rate of return for an investment. Its syntax is

```
IRR(values[,guess=0.1])
```

where values are the cash flow values from the investment, and guess is an optional argument in which you provide a guess for the IRR value. A guess is needed for financial transactions that have several possible internal rates of return. This can occur when the investment alternates between negative and positive cash flows several times during its lifetime. For those types of transactions, an initial guess helps Excel locate the final value for the IRR. Without the guess, Excel might not be able to calculate the IRR. If you don’t include a guess, Excel will use an initial guess of 10 percent for the IRR and proceed from there to determine the answer.

> **TIP**
> When you enter values directly in the IRR function, you just enclose them in double quotation marks only if the values are expressed as cell references.

For example, the internal rate of return for a $500 investment that pays $100 in the first year, $150 in the second and third years, and $200 in the fourth year is calculated using the IRR function

```
IRR((-500, 100, 150, 150, 200))
```

which returns a value of 6.96 percent. This indicates that the return for this investment is equally profitable as an account that pays 6.96 percent annual interest.

The order of payments affects the internal rate of return. In the above example, the total amount of money paid back on the investment is $600. However, if the payments were made in the opposite order—$200, $150, $150, and $100—the internal rate of return would be calculated as

```
IRR((-500, 200, 150, 150, 100))
```

which returns a value of 8.64 percent. The increased rate of return is due to the larger payments made earlier with dollars of greater value.

The list of values in the IRR function must include at least one positive cash flow and one negative cash flow, and the order of the values must reflect the order in which the payments are made and the payoffs are received. Like the NPV function, the IRR function assumes that the payments and payoffs occur at evenly spaced intervals. Unlike the NPV function, you include the initial cost of the investment in the values list.

## Calculating the Value of an Investment

- To calculate the net present value when the initial investment is made immediately, use the NPV function with the discount rate and the series of cash flows from the investment. Add the cost of the initial investment (negative cash flow) to the value returned by the NPV function.
- To calculate the net present value when the initial investment is made at the end of the first payment period, use the NPV function with the discount rate and the series of cash returns from the investment. Include the initial cost of the investment as the first value in the series.
- To calculate the internal rate of return, use the IRR function with the cost of the initial investment as the first cash flow value in the series. For investments that have several positive and negative cash flow values, include a guess to aid Excel in finding a reasonable internal rate of return value.

You will calculate the internal rate of return from the investment in QR Shopper.

### To calculate the internal rate of return for the investment:

- 1. In cell C28, enter the formula =IRR(B18:B23), where the range B18:B23 contains the initial investment and the returns that investors can expect. The internal rate of return is 10.43 percent.
- 2. Select cell C28. See Figure 9-27.

Figure 9-27 Internal rate of return

![](img/bfb362756a85d7209eea121a5a434438_610_0.png)

Based on the IRR calculation, Ryan can tell potential company investors that they will receive a 10.43 percent return on their investments. If this analysis is correct, that would seem like a worthwhile return compared to other competing investments.

## Decision Making: Using NPV and IRR to Compare Investments

Businesses often have several investment options. In general, they want investments that have positive net present values or internal rates of return that are higher than a specified rate. In comparing two investments, businesses usually want to select the investment with the higher net present value or the higher internal rate of return.

If they rely on the net present value, they can receive contradictory results depending on the value specified for the desired rate of return. For example, consider the following two returns from an initial investment of $1,000. Option 1 has a higher net present value when discount rates are greater than 9 percent, while Option 2 has a higher net present value when the discount rate is 9 percent or less.

| Options | Investment | Year 1 | Year 2 | Year 3 | Year 4 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Option 1 | -$1,000 | $350 | $350 | $350 | $350 |
| Option 2 | -$1,000 | 0 | 0 | 0 | $1,600 |

Using the internal rate of return instead of the net present value can also lead to contradictory results. This often occurs when an investment includes several switches between positive and negative cash flows during its history. In those situations, more than one internal rate of return value could fit the data.

To choose between two or more investments, it is a good idea to graph the net present value for each investment against different possible rates of return. By comparing the graphs, you can reach a decision about which investment is the most profitable and under what conditions.
