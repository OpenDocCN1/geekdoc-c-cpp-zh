
| | PMT | $1,000 | 0.5% | Apply to Principal | Balance |
|---|---|---|---|---|---|
| Number | Amount | Interest | | $560,000 | |
| 1 | $1,000 | $300 | $700 | $59,300 | |
| 2 | $1,000 | $297 | $703 | $58,597 | |
| 3 | $1,000 | $293 | $707 | $57,890 | |
| 4 | $1,000 | $289 | $711 | $57,179 | |

| | PMT | $1,000 | 0.5% | Apply to Principal | Balance |
|---|---|---|---|---|---|
| Number | Amount | Interest | | $60000 | |
| 1 | =PMT | =N*1 | =K4-L4 | =N3-M4 | |
| 2 | =PMT | =N4*1 | =K5-L5 | =N4-M5 | |
| 3 | =PMT | =N5*1 | =K6-L6 | =N5-M6 | |
| 4 | =PMT | =N6*1 | =K7-L7 | =N6-M6 | |

| J | K | L | M | N | O |
|---|---|---|---|---|---|
| 57 | 54 | $1,000 | $88 | $912 | $16,728 |
| 58 | 55 | $1,000 | $84 | $916 | $15,812 |
| 59 | 56 | $1,000 | $79 | $921 | $14,891 |
| 60 | 57 | $1,000 | $74 | $926 | $13,965 |
| 61 | 58 | $1,000 | $70 | $930 | $13,035 |
| 62 | 59 | $1,000 | $65 | $935 | $12,100 |
| 63 | 60 | $1,000 | $61 | $939 | $11,161 |

FIGURE 6.4 Initial amortization table.

| J | K | L | M | N | O | P | Q |
|---|---|---|---|---|---|---|---|
| 55 | 52 | $1,000 | $97 | $903 | $18,547 | | |
| 56 | 53 | $1,000 | $93 | $907 | $17,640 | | |
| 57 | 54 | $1,000 | $88 | $912 | $16,728 | | |
| 58 | 55 | $1,000 | $84 | $916 | $15,812 | | |
| 59 | 56 | $1,000 | $79 | $921 | $14,891 | | |
| 60 | 57 | $1,000 | $74 | $926 | $13,965 | | |
| 61 | 58 | $1,000 | $70 | $930 | $13,035 | | |
| 62 | 59 | $1,000 | $65 | $935 | $12,100 | | |
| 63 | 60 | $1,000 | $61 | $939 | $11,161 | | |

| J | K | L | M | N |
|---|---|---|---|---|
| 2 | | PMT | $1,160 | Balance |
| Number | Amount | Interest | Apply to Principal | $60,000 |
| 1 | $1,160 | $300 | $860 | $59,140 |
| 2 | $1,160 | $296 | $864 | $58,276 |
| 3 | $1,160 | $291 | $869 | $57,407 |
| 4 | $1,160 | $287 | $873 | $56,534 |
| 5 | $1,160 | $283 | $877 | $55,657 |

| J | K | L | M | N | O |
|---|---|---|---|---|---|
| 59 | 56 | $1,160 | $29 | $1,131 | $5,482 |
| 60 | 57 | $1,160 | $23 | $1,137 | $3,445 |
| 61 | 58 | $1,160 | $17 | $1,143 | $2,303 |
| 62 | 59 | $1,160 | $12 | $1,148 | $1,154 |
| 63 | 60 | $1,160 | $6 | $1,154 | $0 |

FIGURE 6.5 Using Goal Seek to determine the loan payment.

Since this is a common scenario, Excel provides a PMT function that automatically determines the required payment for a given initial loan balance, interest rate, and number of payments. There is a shortcut formula that is the basis for this function

```
PMT = L \frac{i(i+1)^n}{(i+1)^n - 1} (6.5)
```

where
PMT: loan payment each period
L: original loan amount
i: interest rate per period
n: number of periods

The syntax for the PMT function is

```
=PMT(i,n,L)
```

and it will produce the same result (although a negative number) we determined using Goal Seek in Figure 6.5.

As a point of clarification, the interest rates we have used are per loan period. If the period is a month, that would require an adjustment to the annual interest rate. When a loan is compounded more frequently, such as monthly instead of annually, more interest is paid. A formula that describes this is

```
(i + 1)^j - 1 (6.6)
```

As a typical example, if we consider a monthly interest rate of 1% over 12 periods, a year, the formula result is about 12.7%, or 0.7% more than taking an interest rate of 12% for a period of one year. A question is what happens when we keep the overall term, increase the number of periods and express the interest rate as 12%/n. If we consider the limit, it becomes

```
\lim_{n \to \infty} (1 + \frac{i}{n})^n - 1 = e^i - 1 (6.7)
```

Equation 6.7 is called continuous compounding and represents the maximum interest available. For our example, the result is approximately 12.75%.

Some confusion can result in quoting annual interest rates when the compounding period is less, typically monthly. There is a term in common use, the annual percentage rate or APR. The APR is not the true annual rate but rather is used to determine the monthly rate by dividing it by 12. So, concluding this example, an APR of 12% represents a monthly rate of 1% and a true annual rate of about 12.7%.

Excel has many financial functions, and we will not introduce all of them here. However, we choose to illustrate the RATE and NPER functions, which are complementary to the PMT function. The RATE function determines the interest rate required for a loan to be paid down with a given payment over a given number of periods. This function performs an iterative calculation and so requires an initial estimate of the interest rate. The NPER function determines the number of periods required to pay down a loan with a given payment and interest rate. The syntax for these two functions is

```
RATE(n,pmt,pv,fv,type,guess)
NPER(i,pmt,pv,fv,type)
```

where the arguments are as before with the addition of the guess argument. Note also that the functions provide the flexibility of specifying a present value, pv, or initial balance and a final value, fv, or final balance. For the loan scenario, the pv argument is the initial loan balance, and the fv is typically zero. The type argument is, as before, to describe whether payments are at the beginning or end of the period. For a loan calculation, these are usually at the end, i.e., type = 0, the default.

Using the example from Figure 6.5,
=RATE(60,-1200,60000) <=> 0.32% (per month, APR ≈ 3.8%)
=NPER(5%,1000,60000) <=> -28.4 (about 29 periods required)

This concludes our description of the basic financial functions. Later, in considering profitability measures, we will introduce additional built-in functions.

## 6.2 FINANCIAL FLOW IN MANUFACTURING OPERATIONS

Businesses operate based on cash, and this includes the manufacturing/process industries. Figure 6.6 depicts in general terms the flow of the cash/production cycle (Higgins, 2007). A primary path from the cash reserve is to convert cash into product inventory via production. This occurs via operating and fixed costs that include acquisition of raw materials. Cash is also used to make capital investments and obtain fixed assets. A key activity that often involves engineers and scientists is determining the financial viability of these investments, and we will concentrate on that later in this chapter.

The company converts the inventory back into cash either by direct or credit sales. Outstanding invoices based on sales are noted in accounts receivable. There is a separate detail for credit purchases, such as for raw materials and equipment, which is called accounts payable. Also, the use of equity and debt to generate cash is an important element. The conversion of cash into inventory and return to cash via sales is called the operating or working capital cycle.

As production occurs and time passes, the value of fixed assets decreases. To obtain a balance, accountants consider this reduction or depreciation to be transferred to value in the inventory. At a minimum, cash must be invested in fixed assets to replace depreciation and maintain production capacity.

A logical goal is to return more to cash reserves than leaves. Cash is also distributed as dividends to shareholders for a publicly held corporation and expensed as interest related to debt. It is important to understand that cash flow and profit are not equal. Cash flow is the lifeblood of the organization, and, if it gets out of balance, it can lead to insolvency and failure of the business.

Figure 6.7 provides more detail of the operating cycle that assists in creating a cash flow statement or table that focuses on analysis of proposed investments. The diagram depicts cash flow during a period of time, typically a year. A question that arises in preparing a cash flow table is when the transfers occur.

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_181_0.png)

FIGURE 6.6 The cash flow/production cycle.

For example, sales income may be accounted for at the end of the period, and capital investment may be at the beginning of the period. In cases with more detail, this accounting may be distributed across the time period. The typical, simplified analysis has all items at the end of the time period.

Variable costs are those that scale with the production rate of the process, such as the costs of raw materials and utilities. Fixed costs, as the name implies, do not depend on production rate and include such factors as labor, maintenance, overhead, and insurance.

An important detail in the figure is how depreciation is handled. In a sense, it is a tax benefit since it is subtracted from gross income to get taxable income, and then it is added back in to get net income for net cash flow. Naively, we might expect that the company would divert cash into a depreciation fund representing savings for replacement. This is not the case. When replacement is required, this is accounted for by capital investment, and there may be an associated salvage value for the equipment replaced.

In analyzing a business project, there are variations in cash flow over the period considered, often many years. For a new manufacturing facility, the initial years may represent capital investment in construction and startup, and, consequently, the annual cash flows are negative. Later, the cash flows are positive, and the financial feasibility of the project requires that these pass the deficit at the beginning of the project. Assuming that there is debt accrued for capital investment, the cost of capital (interest rate) must be included in the analysis.

This description provides us the background to consider cash flow tables for projects and later review measures of profitability that are used in the decision to go forward with projects.

### 6.3 CONSTRUCTING CASH FLOW TABLES

The overall financial status of a business is represented in different ways. A common one is the _balance sheet_. It is a snapshot of the finances of a business and commonly includes two adjacent years, noting changes from one to the next. Two related presentations are the income and the cash flow statements. Although there are general standards and expectations for these statements, they will differ from company to company in the details.

The general format of the balance sheet is to list assets, liabilities, and equity in separate categories. The _assets_ category will include cash, accounts receivable, inventories, property, and equipment. _Liabilities_ include debt, accounts payable, expenses, and taxes. _Equity_ includes retained earnings and, for a publicly held business, includes stock holdings. The sum of liabilities and equity always equals assets.

The income and cash flow statements describe the dynamics of a business’ finances. The income statement accounts for changes in equity by partitioning those into income and expenses. It shows the difference between income and expenses as earnings or net income.
