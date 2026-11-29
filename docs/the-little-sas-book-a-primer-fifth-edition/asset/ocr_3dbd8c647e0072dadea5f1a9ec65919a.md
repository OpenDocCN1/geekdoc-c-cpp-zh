Highlights of the output are

+   1. **Source** source of variation
+   2. **DF** degrees of freedom for the model, error, and total
+   3. **Sum of Squares** sum of squares for the portion attributed to the model, error, and total
+   4. **Mean Square** mean square (sum of squares divided by the degrees of freedom)
+   5. **F Value** F value (mean square for model divided by the mean square for error)
+   6. **Pr > F** significance probability associated with the F statistic
+   7. **R-Square** R-square
+   8. **Coeff Var** coefficient of variation
+   9. **Root MSE** root mean square error
+   10. **Height Mean** mean of the dependent variable

Because the effect of Region is significant ($p=.0051$), we conclude that there are differences in the mean heights of girls from the four regions. The SCHEFFÉ option in the MEANS statement compares the mean heights between the regions. Letters are used to group means, and means with the same letters are not significantly different from each other (at the 0.05 level). The following results show that your friend’s daughter is partially correct—one region (South) has taller girls than her region (West) but no other two regions differ significantly in mean height.

# Girls' Heights from Four Regions
The ANOVA Procedure
Scheffé's Test for Height

> **Note:** This test controls the Type I experimentwise error rate.

| | |
| --- | ---: |
| Alpha | 0.05 |
| Error Degrees of Freedom | 60 |
| Error Mean Square | 13.89958 |
| Critical Value of $F$ | 2.75808 |
| Minimum Significant Difference | 3.7902 |

Means with the same letter are not significantly different.
| Scheffé Grouping | Mean | N | Region |
| --- | ---: | ---: | --- |
| A | 63.500 | 16 | South |
| A | | | |
| B | A | 60.750 | 16 | North |
| B | A | | |
| B | A | 60.063 | 16 | East |
| B | | | |
| B | | 58.688 | 16 | West |