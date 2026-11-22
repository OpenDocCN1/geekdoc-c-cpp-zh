![](bbox=[0.18, 0.1, 0.4, 0.39])

Figure 4-26 Diagram of the logic in the do-while loop in Figure 4-25

In the application in Figure 4-25, after the user enters the original sales figure and the number of years for the projection, the do-while loop begins. The goal for year 1 (the original amount) is displayed, and then the sales amount is increased for the next year. The count is increased and then the first comparison is made. No matter what the outcome of this comparison, the loop body has executed once, ensuring there always will be output. Figure 4-27 shows the projections when a salesperson sells $20,000 worth of merchandise in the current year and asks for a five-year projection. Figure 4-28 shows the output when a salesperson sells $20,000 worth of merchandise but asks for 0 years of projections. Even though the years value is 0, the loop executes once, producing some output. After the loop executes, the decision is made that stops the loop from recycling.

![](bbox=[0.19, 0.62, 0.65, 0.75])

Figure 4-27 Output of program in Figure 4-25 when user enters 20000.00 and 5

![](bbox=[0.19, 0.8, 0.6, 0.88])

Figure 4-28 Output of program in Figure 4-25 when user enters 20000.00 and 0