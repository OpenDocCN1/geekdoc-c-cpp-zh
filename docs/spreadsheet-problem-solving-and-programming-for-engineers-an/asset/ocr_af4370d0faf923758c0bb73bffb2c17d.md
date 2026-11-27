complementary to the PMT function. The RATE function determines the interest rate required for a loan to be paid down with a given payment over a given number of periods. This function performs an iterative calculation and so requires an initial estimate of the interest rate. The NPER function determines the number of periods required to pay down a loan with a given payment and interest rate. The syntax for these two functions is

```
RATE(n,pmt,pv,fv,type,guess)
NPER(i,pmt,pv,fv,type)
```

where the arguments are as before with the addition of the guess argument. Note also that the functions provide the flexibility of specifying a present value, pv, or initial balance and a final value, fv, or final balance. For the loan scenario, the pv argument is the initial loan balance, and the fv is typically zero. The type argument is, as before, to describe whether payments are at the beginning or end of the period. For a loan calculation, these are usually at the end, i.e., type = 0, the default.

Using the example from Figure 6.5,
=RATE(60,-1200,60000) <=> 0.32% (per month, APR <= 3.8%)
=NPER(5%,1000,60000) <=> <= -28.4 (about 29 periods required)

This concludes our description of the basic financial functions. Later, in considering profitability measures, we will introduce additional built-in functions.

# 6.2 FINANCIAL FLOW IN MANUFACTURING OPERATIONS

Businesses operate based on cash, and this includes the manufacturing/process industries. Figure 6.6 depicts in general terms the flow of the cash/production cycle (Higgins, 2007). A primary path from the cash reserve is to convert cash into product

![](bbox=[0.2, 0.66, 0.78, 0.89])

FIGURE 6.6 The cash flow/production cycle.