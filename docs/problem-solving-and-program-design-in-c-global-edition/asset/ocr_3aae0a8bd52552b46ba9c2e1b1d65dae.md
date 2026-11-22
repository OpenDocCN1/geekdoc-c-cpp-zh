# 5.3 Computing a Sum or a Product in a Loop

Loops often accumulate a sum or a product by repeating an addition or multiplication operation as demonstrated in Examples 5.1 and 5.2.

EXAMPLE 5.1 The program in Fig. 5.4 has a while loop similar to the loop in Fig. 5.2. Besides displaying each employee's pay, it computes and displays the company's total payroll. Prior to loop execution, the statements total_pay = 0.0; count_emp = 0; initialize both total_pay and count_emp to 0, where count_emp is the counter variable. Here total_pay is an accumulator variable, and it accumulates the total payroll value. Initializing total_pay to 0 is critical; if you omit this step, your final total will be off by whatever value happens to be stored in total_pay when the program begins execution. In the loop body, the assignment statement total_pay = total_pay + pay; /* Add next pay. */ adds the current value of pay to the sum being accumulated in total_pay. Consequently, the value of total_pay increases with each loop iteration. Table 5.2 traces the effect of repeating this statement for the three values of pay shown in the sample run. Recall that iteration means a pass through the loop.

accumulator a variable used to store a value being computed in increments during the execution of a loop

# FIGURE 5.4 Program to Compute Company Payroll

```
/* Compute the payroll for a company */
#include <stdio.h>
int
main(void)
{
   double total_pay; /* company payroll     */
   int count_emp;    /* current employee    */
   int number_emp;   /* number of employees */
   double hours;     /* hours worked        */
   double rate;      /* hourly rate         */
   double pay;       /* pay for this period */
```