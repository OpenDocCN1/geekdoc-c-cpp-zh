![](bbox=[0.256, 0.113, 0.735, 0.323])

Figure 7.17: Fault detection effectiveness across different fault categories.

the exclusive MR is added. Further, the addition of the inclusive MR does not improve the fault detection effectiveness significantly. These results show that testing using the most effective MRs first will result in achieving a higher overall fault detection effectiveness quickly. This will be especially useful when there are limitations on the testing time or budget.

# 7.6.3 Effectiveness of Detecting Different Fault Categories

Finally we look at the effectiveness of the MT based automated unit testing approach for detecting faults in different fault categories. $\mu$Java supports the insertion of faults in seven fault categories as listed in Table 7.4. For our code corpus mutants in the shift operator category were not generated, since none of the functions used any shift operators. Figure 7.17 shows the effectiveness of detecting faults in the other six categories.

As shown in Figure 7.17, faults in the assignment category reported the highest detection percentage. Faults in this category refers to faults made with the basic assignment operator (i.e. assigning the value of the right side expression to the left side variable in Java) and faults with short cut assignment operators (i.e. (1) +=, (2) --, (3) *=, (4) /=, (5) %=, (6) &=, (7) |=, (8) ^=, (9) <<=, (10) >>=, and (11) >>>=). $\mu$Java creates these faults by replacing these operators with another in the same category. Therefore the results suggest that the set of MRs that we used in this study are highly effective in identifying faults related to assignment operator replacement.

The lowest effectiveness was reported for faults associated with conditional operators as shown in Figure 7.17. These faults are created by inserting, deleting and replacing conditional operators (i.e binary conditional operators - (1) &&, (2) ||, (3) &, (4) |, and (5) $\wedge$. Unary conditional operators - !) in Java.