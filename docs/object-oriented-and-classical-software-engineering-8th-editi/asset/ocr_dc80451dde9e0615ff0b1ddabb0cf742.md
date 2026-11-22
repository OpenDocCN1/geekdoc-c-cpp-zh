# FIGURE 14.16 The detailed design of method computeEstimatedFunds- of class EstimateFunds- for Week of the MSG Foundation case study.

```
public static void computeEstimatedFunds( )
   This method computes the estimated funds available for the week.
   {
      float expectedWeeklyInvestmentReturn;      (expected weekly investment return)
      float expectedTotalWeeklyNetPayments = (float) 0.0;   (expected total mortgage payments
                                                      less total weekly grants)
      float estimatedFunds = (float) 0.0;         (total estimated funds for week)
      Create an instance of an investment record.
      Investment inv = new Investment ( );
      Create an instance of a mortgage record.
      Mortgage mort = new Mortgage ( );
      Invoke method totalWeeklyReturnOnInvestment.
      expectedWeeklyInvestmentReturn = inv.totalWeeklyReturnOnInvestment ( );
      Invoke method expectedTotalWeeklyNetPayments      (see Figure 14.17)
         expectedTotalWeeklyNetPayments = mort.totalWeeklyNetPayments ( );
      Now compute the estimated funds for the week.
      estimatedFunds = (expectedWeeklyInvestmentReturn
         - (MSGApplication.getAnnualOperatingExpenses ( ) / (float) 52.0)
         + expectedTotalWeeklyNetPayments);
      Store this value in the appropriate location.
      MSGApplication.setEstimatedFundsForWeek (estimatedFunds);
   } // computeEstimatedFunds
```

One aspect of this iteration and incrementation is the identification of methods and their allocation to the appropriate classes. Another aspect is performing the detailed design. These two steps constitute the object-oriented design component of the design workflow. In addition to performing the object-oriented design, many decisions have to be made as part of the design workflow. One such decision is the selection of the programming language in which the software product will be implemented. This process is described in detail in Chapter 15. Another decision is how much of existing software products to reuse in the new software product to be developed. Reuse is described in Chapter 8. Portability is another important design decision; this topic, too, is described in Chapter 8. Also, large software products are often implemented on a network of computers; yet another design decision is the allocation of each software component to the hardware component on which it is to run. The major motivation behind the development of the Unified Process was to present a methodology that could be used to develop large-scale software products, typically, 500,000 lines of code or more. On the other hand, the implementations of the MSG Foundation case study in Appendices H and I are less than 5000 lines of C++ and Java, respectively. In other