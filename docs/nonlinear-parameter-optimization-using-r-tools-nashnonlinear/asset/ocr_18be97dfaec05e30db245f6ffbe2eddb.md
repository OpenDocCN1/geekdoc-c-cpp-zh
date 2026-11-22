```
## Siter
## [1] 1
##
##
## $estim.prec
## [1] 2
```

# 4.3.4 A hypothequial question

In Canada, mortgages fall under the Canada Interest Act. This has an interesting clause:

> 6. Whenever any principal money or interest secured by mortgage of real estate is, by the mortgage, made payable on the sinking fund plan, or on any plan under which the payments of principal money and interest are blended, or on any plan that involves an allowance of interest on stipulated repayments, no interest whatsoever shall be chargeable, payable, or recoverable, on any part of the principal money advanced, unless the mortgage contains a statement showing the amount of such principal money and the rate of interest thereon, calculated yearly or half-yearly, not in advance.

This clause allowed the author to charge rather a high fee to recalculate the payment schedule for a private lender who had, in a period when the annual rate of interest was around 20% in the early 1980s, used a US computer program. The borrower wanted to make monthly payments. This is feasible in Canada, but we must do the calculations with a rate that is equivalent to the half-yearly rate. So if the annual rate is R%, the semiannual rate is R/2%, and we want compounding at a monthly rate that is equal to this semiannual rate. That is,

$(1 + I/100)^6 = (1 + R/200)$ (4.8)

and our root-finding problem is the solution of

$A(I) = (1 + I/100)^6 - (1 + R/200) = 0$ (4.9)

We can actually write down a solution, of course, as

$I = 100 * ((1 + R/200)^{(1/6)} - 1)$ (4.10)

A textbook (and possibly dangerous) approach to this has been to plug this formula into a spreadsheet or other system (including R). The difficulty is that approximations to the fractional (1/6) power are just that, approximations. And the answer for low interest rates are bound to give digit cancellation when we subtract 1 from the (1/6) root of a number not very different from 1. However, R does, in fact, a good job. Using uniroot on the function A(I) above is also acceptable if the tolerance is specified and small, otherwise we get a rather poor answer.