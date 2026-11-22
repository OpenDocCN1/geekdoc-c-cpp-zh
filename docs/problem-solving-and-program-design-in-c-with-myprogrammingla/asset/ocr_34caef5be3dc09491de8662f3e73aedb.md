line 272 causes the divide by zero error shown. Some execution environments would not detect this error, but would run to completion with meaningless results.

# Undetected Errors

Many execution errors may not prevent a C program from running to completion, but they may simply lead to incorrect results. Therefore, it is essential that you predict the results your program should produce and verify that the actual output is correct.

A very common source of incorrect results in C programs is the input of a mixture of character and numeric data. Errors can be avoided if the programmer always keeps in mind scanf's different treatment of the %c placeholder on the one hand and of the %d and %f placeholders on the other. We noted that scanf first skips any blanks and carriage returns in the input when a numeric value is scanned. In contrast, scanf skips nothing when it scans a character unless the %c placeholder is preceded by a blank.

Figure 2.18 shows what appears to be a minor revision to the start of function main for the supermarket coin value processor program from Fig. 2.13. We have added an integer variable year, and we ask for a value of year before getting the user's

# FIGURE 2.18 Revised Start of main Function for Supermarket Coin Value Program

```
int
main(void)
{
    char first, middle, last; /* input - 3 initials */
    int pennies, nickels; /* input - count of each coin type */
    int dimes, quarters; /* input - count of each coin type */
    int dollars; /* input - count of each coin type */
    int change; /* output - change amount */
    int total_dollars; /* output - dollar amount */
    int total_cents; /* total cents */
    int year; /* input - year */
    /* Get the current year. */
    printf("Enter the current year and press return> ");
    scanf("%d", &year);
    /* Get and display the customer's initials. */
    printf("Type in 3 initials and press return> ");
    scanf("%c%c%c", &first, &middle, &last);
    printf("\n%s%s%s, please enter your coin information for %d.\n",
           first, middle, last, year);
    ...
```