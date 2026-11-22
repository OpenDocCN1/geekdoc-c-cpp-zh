# FIGURE 13.33 The description of the Estimate Funds Available for Week use case.

# Brief Description

The Estimate Funds Available for Week use case enables an MSG Foundation staff member to estimate how much money the Foundation has available that week to fund mortgages.

# Step-by-Step Description

+   1. For each investment, extract the estimated annual return on that investment. Summing the separate returns and dividing the result by 52 yields the estimated investment income for the week.
+   2. Determine the estimated MSG Foundation operating expenses for the week by extracting the estimated annual MSG Foundation operating expenses and dividing by 52.
+   3. For each mortgage:
+      3.1 The amount to be paid this week is the total of the principal and interest payment and 1/12th of the sum of the annual real-estate tax and the annual homeowner's insurance premium.
+      3.2 Compute 28 percent of the couple's current gross weekly income.
+      3.3 If the result of Step 3.1 is greater than the result of Step 3.2, then the mortgage payment for this week is the result of Step 3.2, and the amount of the grant for this week is the difference between the result of Step 3.1 and the result of Step 3.2. Otherwise, the mortgage payment for this week is the result of Step 3.1, and there is no grant this week.
+      3.4 Summarize the mortgage payments of Steps 3.3 and 3.4 yields the estimated total mortgage payments for the week.
+   4. Summarize the mortgage payments of Steps 3.3 and 3.4 yields the estimated total mortgage payments for the week.
+   5. Summing payments for mortgages of Step 3.3 yields the estimated total grant payments for the week.
+   6. Add the results of Steps 1 and 4 and subtract the results of Steps 2 and 5. This is the total amount available for mortgages for the current week.
+   7. Print the total amount available for new mortgages during the current week.

on investment is summed for each investment and the result divided by 52. This extraction of the estimated weekly return is modeled in Figure 13.36 by message 3: Request estimated return on investments for week from : Estimate Funds for Week Class to : Investment Class followed by message 4: Return estimated weekly return on investments in the reverse direction, that is, back to the object that is controlling the computation.

In step 2 of the scenario (Figure 13.35), the weekly operating expenses are estimated by taking the estimated annual operating expenses and dividing by 52. This extraction of the weekly return is modeled in Figure 13.36 by message 5: Request estimated operating expenses for week from : Estimate Funds for Week Class to : MSG Application Class followed by message 6: Return estimated operating expenses for week in the other direction.

In steps 3, 4, and 5 of the scenario (Figure 13.35), two estimates are determined, namely the estimated grants for the week and the estimated payments for the week. This is modeled in Figure 13.36 by message 7: Request estimated grants and