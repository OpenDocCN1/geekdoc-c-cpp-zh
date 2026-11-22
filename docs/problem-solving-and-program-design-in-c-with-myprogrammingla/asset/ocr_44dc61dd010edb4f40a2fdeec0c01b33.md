As shown in the structure chart, we use functions to implement all but steps 2 and 5. Each function name appears below the subproblem it solves. Next, we turn our attention to the function subprograms. We will discuss each function except instruct_water, which is straightforward.

# ANALYSIS AND DESIGN OF COMP_USE_CHARGE

The structure chart shows that function comp_use_charge computes a value for use_charge based on data stored in previous and current. The data requirements and algorithm follow.

# DATA REQUIREMENTS FOR COMP_USE_CHARGE

```
Input Parameters
int previous /* meter reading from previous quarter
in thousands of gallons */
int current /* meter reading from current quarter */
```

```
Return Value
double use_charge /* charge for actual water use */
```

```
Program Variable
int used /* thousands of gallons used this quarter */
```

```
Relevant Formulas
used = current meter reading – previous meter reading
use charge = used x charge per thousand gallons
```

# ALGORITHM FOR COMP_USE_CHARGE

+   1. used is current – previous
+   2. use_charge is used * PER_1000_CHG

# ANALYSIS AND DESIGN OF COMP_LATE_CHARGE

Function comp_late_charge returns a late charge of $2.00 or $0.00 depending on the unpaid balance. Consequently, it requires a decision step as shown in the algorithm that follows.

# DATA REQUIREMENTS FOR COMP_LATE_CHARGE

```
Input Parameter
double unpaid /* unpaid balance of previous bill */
```

```
Return Value
double late_charge /* charge for nonpayment of part
of previous balance */
```