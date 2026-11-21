# Introduction to Financial Functions

Financial functions are used to analyze loans, investments, and business statistics. Figure 4-1 lists some of the many Excel financial functions that are often used in business applications.

Figure 4-1 Financial functions for loans and investments

| Function | Description |
| :--- | :--- |
| PV(rate,nper,pmt[,fv=0][,type=0]) | Calculates the future value of an investment, where rate is the interest rate per period, nper is the total number of periods, pmt is the payment in each period, pv is the present value of the investment, and type indicates whether payments should be made at the end of the period (0) or the beginning of the period (1) |
| PMT(rate,nper,pv[,fv=0][,type=0]) | Calculates the payments required each period on a loan or an investment, where fv is the future value of the investment |
| IPMT(rate,per,nper,pv[,fv=0][,type=0]) | Calculates the amount of a loan payment devoted to paying the loan interest, where per is the number of the payment period |
| PPMT(rate,per,nper,pv[,fv=0][,type=0]) | Calculates the amount of a loan payment devoted to paying off the principal of a loan |
| PV(rate,nper,pmt[,fv=0][,type=0]) | Calculates the present value of a loan or an investment based on periodic, constant payments |
| NPER(rate,pmt,pv[,fv=0][,type=0]) | Calculates the number of periods required to pay off a loan or an investment |
| RATE(nper,pmt,pv[,fv=0][,type=0]) | Calculates the interest rate of a loan or an investment based on periodic, constant payments |

The PMT function is used to calculate the payments required to completely repay a mortgage or other type of loan. Before you can use the PMT function, you need to understand some of the concepts and definitions associated with loans. The cost of a loan to the borrower is largely based on three factors—the principal, the interest, and the time required to repay the loan. Principal is the amount of the loan. Interest is the amount added to the principal by the lender. You can think of interest as a kind of “user fee” because the borrower is paying for the right to use the lender’s money. Generally, interest is expressed at an annual percentage rate, or APR. For example, an 8 percent APR means that the annual interest rate on the loan is 8 percent of the amount owed to the lender.

An annual interest rate is divided by the number of payments per year (often monthly or quarterly). So, if the 8 percent annual interest rate is paid monthly, the resulting monthly interest rate is 1/12 of 8 percent, or about 0.67 percent per month. If payments are made quarterly, then the interest rate per quarter would be 1/4 of 8 percent, or 2 percent per quarter.

The third factor in calculating the cost of a loan is the time required to repay the loan, which is specified as the number of payment periods. The number of payment periods is based on the length of the loan multiplied by the number of payments per year. For example, a 10-year loan that is paid monthly has 120 payment periods (that is, 10 years × 12 months per year). If that same 10-year loan is paid quarterly, it has 40 payment periods (10 years × 4 quarters per year).