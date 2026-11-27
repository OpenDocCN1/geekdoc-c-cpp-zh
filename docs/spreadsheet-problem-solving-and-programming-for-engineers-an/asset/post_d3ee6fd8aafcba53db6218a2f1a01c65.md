
### 5.10

Figure P5.10 illustrates a mechanical linkage of four rigid bars with the two lower vertices being fixed. As this linkage is rotated back and forth, the two vertical members and the upper horizontal member move, but their movement is constrained by the linkage.

Following the diagram, as the angle \(\theta_1\) is increased from 0 to \(180^\circ\), the angle \(\theta_2\) responds according to the linkage relationship. The equation that constrains the linkage movement is

\(\overline{AD} = \overline{AB} \cos \theta_1 - \overline{CD} \cos \theta_2 + \sqrt{\overline{BC}^2 - (\overline{CD} \sin \theta_2 - \overline{AB} \sin \theta_1)^2}\)

For the following values, set up a spreadsheet to solve for \(\theta_2\) given a value of \(\theta_1\) using the Solver. Note: This will not be a “live” calculation, so it won’t be possible to use a data table for a range of \(\theta_1\) values. Use \(\theta_1 = 20^\circ\) for your test case.

\(\overline{AB} = 1.5 \text{ m}, \overline{BC} = 6 \text{ m}, \overline{CD} = 3.5 \text{ m}, \text{and } \overline{AD} = 5 \text{ m}\)

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_174_0.png)

**FIGURE P5.10** Four-bar linkage.

### 5.11

Consider the bin design depicted in Figure P5.11. It has a conical base and a hemispherical top. If the total volume of the bin is to be 5 m\(^3\), and the conical angle must be kept below \(40^\circ\) for wheat flour storage, what are the dimensions of the bin that minimize its surface area?

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_174_1.png)

**FIGURE P5.11** Conical bin with hemispherical cap.

### 5.12

A production process for three different specialized electronic parts uses three materials: copper, polystyrene, and neoprene. The amounts of these materials required to produce each component are presented in Table P5.11.

- a. If 4 kg of copper, 0.8 kg of polystyrene, and 0.6 kg of neoprene have been ordered, use the Solver to determine how many components can be produced. You will need to incorporate constraints so that the number of components is either positive or zero.
- b. How would the situation change if you had ordered 100 kg of copper, 25 kg of polystyrene, and 9 kg of neoprene?
- c. Repeat parts (a) and (b) but require integer constraints on the number of components. This is one of the drop-down options in the Add Constraint dialog window. Observe and comment on the differences in your results.

**TABLE P5.11**
**Amounts Required of Polymeric Materials**

| Component | Copper (g) | Polystyrene (g) | Neoprene (g) |
| :--- | :--- | :--- | :--- |
| A | 15 | 3 | 1.2 |
| B | 17 | 4 | 1.5 |
| C | 19 | 5.5 | 1.9 |

Hint: In setting up the spreadsheet for the Solver, establish three cells for the numbers of components A, B, and C, and enter trial values. Use these and the table values to compute the amounts of copper, polystyrene, and neoprene consumed in manufacturing. Enter the amounts ordered, and compute the differences between these and the amounts consumed. Compute the sum of squares of these differences, and have the Solver minimize this sum by adjusting the number of components. Add constraints to the Solver setup to require the numbers of components to be integers.

### NOTES

- 1. Hold down the Alt key while pressing T then I.
- 2. The angle of repose of granular material is the angle of the conical side for a pile of the material poured onto a flat surface like the ground.
- 3. Because of other factors, such as humidity, clumping, and friction on the inner walls, this still may not be adequate, and it is common to add vibration to the bin base to maintain flow.

## 6 Financial Calculations

### CHAPTER OBJECTIVES

- Understand Excel's basic economic functions and how to use them for financial calculations
- Appreciate a general scheme of financial flow in manufacturing operations
- Be able to set up cash flow spreadsheets to predict project economics over a number of years
- Contrast the different profitability measures and understand how to compute them on the spreadsheet

The origins and the primary users of spreadsheets have always been the business community. Hence, Excel is a very powerful tool for designing, developing, and applying the types of business-oriented computations needed by companies and individuals around the world.

The primary focus of this text is engineering and scientific calculations, not those that are business oriented. However, engineers and scientists inevitably encounter economic analyses in their work, for projects that require funding, cost-benefit analyses, when developing business plans for entrepreneurial start-ups, etc. So, we dedicate a chapter to a brief and selective coverage of financial calculations that we see most often.

To start, we consider Excel's functions that deal with borrowing and lending money. These introduce basic terminology and provide an understanding of how parameter values must be specified. To put the financial functions into context, we will describe the financial flow in manufacturing operations. This will provide the basis for describing and analyzing project economics over a period of years by constructing cash flow tables.

This chapter concludes by introducing profitability measures and how to compute them with Excel's built-in functions. The properties of these measures will be discussed with advice on when to use which one in analyzing projects. Of course, further study on business and project economics is recommended for anyone who will be heavily involved in such calculations.

### 6.1 BASIC ECONOMIC FUNCTIONS

The concept of earning interest on an investment is fundamental to most financial calculations. In its simplest form, this is expressed as the formula

\[FV = PV + i \cdot PV = (1+i)PV \tag{6.1}\]

where
FV: future value of the investment ($)
PV: present value of the investment ($)
i: interest rate over the period expressed as a fraction

If we carry out, or compound, this process over a number of periods, n, Equation 6.1 becomes

\[FV = (1+i)^n PV \tag{6.2}\]

Equation 6.2 can be inverted to determine the present value, PV, given a future value, FV,

\[PV = \frac{FV}{(1+i)^n} \tag{6.3}\]

It is easy to implement these formulas on the spreadsheet. Figure 6.1 illustrates these.

Now, we will expand this scenario and consider either income or payments at each period during the term of the investment. This would apply to situations like paying down loans or judging an investment where income is incremental over the term considered. The table presented in Figure 6.2 illustrates this for the latter scenario.

| | A | B | C | D | E |
|---|---|---|---|---|---|
| 1 | PV | $10,000 | | FV | $50,000 |
| 2 | i | 5% | | i | 10% |
| 3 | n | 30 | | n | 15 |
| 4 | | | | | |
| 5 | FV | $16,288.9 | PV | $11,970.9 | |

| | A | B | C | D | E |
|---|---|---|---|---|---|
| 1 | PV | 10000 | | FV | 50000 |
| 2 | i | 0.05 | | i | 0.1 |
| 3 | n | 10 | | n | 15 |
| 4 | | | | | |
| 5 | FV | =FV(B2,B3,B1) | PV | =E1/(1+E2)^E3 | |

**FIGURE 6.1** Simple interest formulas for future and present value.

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | Period | 3.0% | 2.5% | 3.2% | 1.0% | 2.7% |
| 2 | 1 | $5000 | $3000 | $4000 | $7000 | $1,000 |
| 3 | n | 5 | | | | |
| 4 | PV | $5,796 | $33,311 | $4,306 | $27,326 | $1,022 |
| 5 | | | | | | |
| 6 | Total FV | $241,792 | | | | |

| | H | I | J | K | L | M |
|---|---|---|---|---|---|---|
| 1 | Period | 1.0% | PMT | $4,500 | | |
| 2 | i | 3.0% | $4,500 | $4,500 | $4,500 | $4,500 |
| 3 | n | 5 | | | | |
| 4 | FV | $25,217 | $5,065 | $4,917 | $4,774 | $4,635 |
| 5 | | | | | | |
| 6 | Total FV | $24,608 | | | | |

**FIGURE 6.2** Future value for income distributed over the periods. Two examples.

There are two examples presented in Figure 6.2. The first allows for variable incomes and interest rates in each period, whereas the second has a fixed income (PMT) and interest rate. In each example, it is assumed that the income is accrued at the beginning of the individual period and the interest is accrued at the end. Also, in each case, the future value is computed based on the number of periods remaining, which varies with each income amount.

The second example in Figure 6.2 is common, and Excel provides a built-in FV function to implement the calculation. This is based on the formula

\[FV = PMT \frac{(1+i)^n - 1}{i} \tag{6.4}\]

For Equation 6.4, you will encounter the description and terminology “the future value of an annuity assuming a given discount rate.” The syntax for the Excel formula is

```
FV(i,n,pmt,[pv],[type])
```

where
- i: interest rate as a fraction
- n: number of periods
- pmt: payment or income (as a negative amount) per period
- [pv]: initial present value, can be zero
- [type]: pmt occurs at end (type = 0, default) or beginning (type = 1) of the period

In Figure 6.3, this formula is implemented to yield the same result as that calculated with the table of formulas. Notice that the income amount is negated, and the type is set to 1.

Another common application of financial calculations is the amortization table. It represents the payments made on an initial loan balance that leads to a zero balance at the end of the term. Figure 6.4 illustrates a typical table in its initial form. A payment of $1,000 has been estimated, and you will note that the ending balance after 60 periods (5 years) is not zero.

We can use Goal Seek to adjust a PMT value to drive the final balance to zero. Figure 6.5 shows how this is done. A payment of $1,160 is determined. The amortization table is useful because it shows the entire profile of the loan term. One can make a plot, for example, of the declining balance versus payment number. It is also simple to compute the total amount and interest paid. In this case, those values are $69,598 and $9,598, respectively.

| Total FV | $24,608 | |
| | $24,608 | =FV(1,5,K1,0,1) |

**FIGURE 6.3** Implementing Excel's FV function.
