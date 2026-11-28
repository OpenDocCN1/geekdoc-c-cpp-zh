# Output 5.25 (continued)

| 17 | 0 | 20 | 4 | 16 | 0.90486 | 0.86783 | 0.94346 |
| 18 | 0 | 20 | 4 | 17 | 0.89435 | 0.85524 | 0.93525 |
| 19 | 0 | 20 | 4 | 18 | 0.88381 | 0.84267 | 0.92695 |
| 20 | 0 | 20 | 4 | 19 | 0.87677 | 0.83433 | 0.92137 |
| 21 | 0 | 20 | 4 | 20 | 0.85932 | 0.81381 | 0.90738 |
| 22 | 0 | 20 | 4 | 21 | 0.85237 | 0.80570 | 0.90175 |
| 23 | 0 | 20 | 4 | 22 | 0.84891 | 0.80166 | 0.89894 |
| 24 | 0 | 20 | 4 | 23 | 0.84543 | 0.79762 | 0.89611 |
| 25 | 0 | 20 | 4 | 24 | 0.83166 | 0.78169 | 0.88482 |
| 26 | 0 | 20 | 4 | 25 | 0.82140 | 0.76989 | 0.87634 |
| 27 | 0 | 20 | 4 | 26 | 0.81102 | 0.75799 | 0.86776 |
| 28 | 0 | 20 | 4 | 27 | 0.80413 | 0.75011 | 0.86204 |
| 29 | 0 | 20 | 4 | 28 | 0.79726 | 0.74227 | 0.85631 |
| 30 | 0 | 20 | 4 | 30 | 0.79039 | 0.73445 | 0.85058 |

Note that the BASELINE statement will not produce any output when there are time-dependent covariates defined by the programming statements method. The BASELINE statement will produce output when time-dependent covariates are handled with the counting process method, although the log window will contain the following warning: NOTE: Since the counting process style of response was specified in the MODEL statement, the SURVIVAL= statistics in the BASELINE statement should be used with caution. For most applications, however, this should not be a concern.

# TESTING LINEAR HYPOTHESES WITH CONTRAST OR TEST STATEMENTS

In Chapter 4, I discussed the CLASS statement in PROC LIFEREG, and I showed how to do non-standard hypothesis tests using the estimated covariance matrix of the coefficients. PROC PHREG also has a CLASS statement (in SAS 9.2 and later), but it has many more options than the one in PROC LIFEREG. PROC PHREG also has a TEST statement and a CONTRAST statement that make it easy to test any linear hypothesis about more than one coefficient. As we shall see, these two statements are somewhat redundant. Almost anything you can do with one can be done with the other. Furthermore, if you are already familiar with these statements from other SAS procedures (for example, REG, GLM, LOGISTIC, GENMOD), you won't find much new in this section.

As an example, let's treat the variable EDUC as a CLASS variable in a model for the recidivism data: