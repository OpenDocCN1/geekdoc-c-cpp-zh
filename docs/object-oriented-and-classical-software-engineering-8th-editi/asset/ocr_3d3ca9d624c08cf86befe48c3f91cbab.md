![](bbox=[0.21, 0.1, 0.76, 0.42])

Now the use-case diagram can be improved still further. Consider the top four use cases in Figure 11.38. The three use cases on the right, namely, Estimate Investment Income for Week, Estimate Operating Expenses for Week, and Estimate Payments and Grants for Week, are part of the use case Estimate Funds Available for Week. The usual reason for an <<include>> relationship is when one use case is part of two or more other use cases. For example, Figure 11.41 shows that use case Print Tax Form is part of use cases Prepare Form 1040, Prepare Form 1040A, and Prepare Form 1040EZ, the three primary U.S. tax forms for individuals. In this situation, it makes sense to retain Print Tax Form as an independent use case. Incorporating the operations of Print Tax Form into the other three use cases would mean triplicating that use case.

With regard to Figure 11.38, however, all the included use cases are part of only one use case, namely, Estimate Funds Available for Week—there is no duplication. Accordingly, it makes sense to incorporate those three <<includes>> use cases into Estimate Funds Available for Week, as shown in Figure 11.42, the seventh iteration of the use-case diagram. The resulting fourth iteration of the description of the Estimate Funds Available for Week use case is shown in Figure 11.43.

Now the requirements appear to be correct.

+   - First, they correspond to what the client has requested.
+   - Second, there do not seem to be any faults.
+   - Third, at this stage it would seem that what the client wants coincides with what the client needs.