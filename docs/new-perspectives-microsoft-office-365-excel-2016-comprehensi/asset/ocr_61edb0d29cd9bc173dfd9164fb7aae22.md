# Figure 9-6 Initial payment in the amortization schedule

![](bbox=[0.055, 0.135, 0.88, 0.395])

The formulas for the rest of the amortization schedule are similar to that for the first quarter except that the remaining principal in column C must be reduced by the amount paid toward the principal from the previous quarter.

# To complete the amortization schedule:

+   1. In cell **C10**, enter the formula **=C9+E9** to add the remaining principal at the start of the first quarter to the first quarter principal payment. This calculates the principal remaining at the start of the second quarter of the loan, which is $382,272.

+   2. Copy the formulas in the range **D9:F9** to the range **D10:F10** to calculate the interest, interest, principal, and total payment for the second quarter. The interest due is $4,778, the principal payment is $17,950, and the total payment remains $22,728. The interest due for the second quarter is less than for the first quarter because the remaining principal is lower. As a result, more of the total payment for this quarter is used to reduce the principal.

+   3. Use the fill handle to copy the formulas in the range **C10:F10** to the range **C11:F28**. The formulas are copied into the rest of the rows of the amortization schedule to calculate the remaining principal, interest payment, principal payment, and total payment for each of the remaining 18 quarters of the loan.

+   4. Click the **Auto Fill Options** button , and then click the **Fill Without Formatting** option button. The formulas are entered without overwriting the existing worksheet formatting. Notice that in the last quarterly payment at the end of the fifth year, only $281 of the $22,728 payment is used to pay the interest on the loan. The remaining $22,448 is used to repay the principal.

+   5. In cell **C29**, enter the formula **=C28+E28** to calculate the final balance of the loan after the final payment. The final balance is 0, verifying that the loan is completely repaid at the end of the five-year period. See Figure 9-7.