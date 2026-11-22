
## if Statement with One Alternative

The if statement in the last section has two alternatives but executes only one for a given value of rest_heart_rate. You also can write if statements with a single alternative that executes only when the condition is true.

The if statement diagrammed in Fig. 4.4b

```
if (x != 0.0)
    product = product * x;
```

has one alternative, which is executed only when x is not zero. It causes product to be multiplied by x and the new value to be saved in product, replacing the old value. If x is zero, the multiplication is not performed.

## A Comparison of One and Two Alternative if Statements

### EXAMPLE 4.9

The if statement below has two alternatives.

```
if (csr_or_frgt == 'C')
    printf("Cruiser\n");
else
    printf("Frigate\n");
```

It displays either Cruiser or Frigate, depending on the character stored in the type char variable csr_or_frgt.

### EXAMPLE 4.10

The if statement that follows has one alternative; it displays the message Cruiser only when csr_or_frgt has the value 'C'. Regardless of whether Cruiser is displayed or not, the message Combat ship is displayed.

```
if (csr_or_frgt == 'C')
    printf("Cruiser\n");
printf("Combat ship\n");
```

### EXAMPLE 4.11

The program fragment

```
if csr_or_frgt == 'C'        /* error - missing parentheses */
    printf("Cruiser\n");
printf("Combat ship\n");
```

is an incorrect version of the if statement in Example 4.10. The missing parentheses around the condition is a syntax error that will be detected (and possibly corrected) by the compiler.

The extra semicolon in the first line below

```
if (crsr_or_frgt == 'C'); /* error - improper placement of ; */
    printf("Cruiser\n");
printf("Combat ship\n");
```

does not cause a violation of C syntax rules because the compiler translates the first line as a single-alternative if statement with an empty statement implying no action if the condition is true. The first printf loses its dependency on the value of the condition, so both calls to printf are executed unconditionally.

### if Statement (One Alternative)

FORM: `if (condition) statement;`

EXAMPLE:
```
if (x > 0.0)
    pos_prod = pos_prod * x;
```

INTERPRETATION: If condition evaluates to true (a nonzero value), then statement is executed; otherwise, statement is skipped.

### if Statement (Two Alternatives)

FORM: `if (condition) statement1; else statement2;`

EXAMPLE:
```
if (x >= 0.0)
    printf("positive\n");
else
    printf("negative\n");
```

INTERPRETATION: If condition evaluates to true ( a nonzero value), then statement1 is executed and statement2 is skipped; otherwise, statement1 is skipped and statement2 is executed.

## Program Style Format of the if Statement

All if statement examples in this text indent statement1 and statement2. The word else is typed without indentation on a separate line. The format of the if statement makes its meaning apparent and is used solely to improve program readability; the format makes no difference to the compiler.

## EXERCISES FOR SECTION 4.3

### Self-Check

- 1. What do these statements display?

  - a. 
  ```
  if (12 < 10)
  printf("less");
  else
  printf("not less");
  ```

  - b. 
  ```
  var1 = 25.12;
  var2 = 15.00;
  if (var1 <= var2)
  printf("less or equal");
  else
  printf("greater than");
  ```

- 2. What value is assigned to x when y is 10.0?

  - a. 
  ```
  x = 25.0;
  if (y != (x - 10.0))
  x = x - 10.0;
  else
  x = x / 2.0;
  ```

  - b. 
  ```
  if (y < 15.0)
  if (y >= 0.0)
  x = 5 * y;
  else
  x = 2 * y;
  else
  x = 3 * y;
  ```

  - c. 
  ```
  if (y < 15.0 && y >= 0.0)
  x = 5 * y;
  else
  x = 2 * y;
  ```

### Programming

- 1. Write C statements to carry out the following steps.

  - a. If item is nonzero, then multiply product by item and save the result in product; otherwise, skip the multiplication. In either case, print the value of product.

  - b. Store the absolute difference of x and y in y, where the absolute difference is (x - y) or (y - x), whichever is positive. Do not use the abs or fabs function in your solution.

  - c. If x is 0, add 1 to zero_count. If x is negative, add x to minus_sum. If x is greater than 0, add x to plus_sum.

## 4.4 if Statements with Compound Statements

This section describes if statements having compound statements after the condition or the keyword else. When the symbol { follows the condition or else, the C compiler either executes or skips all statements through the matching }.

Suppose you are a biologist studying the growth rate of fruit flies. The if statement

```
if (pop_today > pop_yesterday) {
    growth = pop_today - pop_yesterday;
    growth_pct = 100.0 * growth / pop_yesterday;
    printf("The growth percentage is %.2f\n", growth_pct);
}
```

computes the population growth from yesterday to today as a percentage of yesterday's population. The compound statement after the condition executes only when today's population is larger than yesterday's. The first assignment computes the increase in the fruit fly population, and the second assignment converts it to a percentage of the original population, which is displayed.

As manager of a company's automobile fleet, you keep records of the safety ratings of the fleet cars. In the if statement that follows, the true task makes a record of an automobile (auto_id) whose crash test rating index (ctri) is at least as low (good) as the cutoff you have established for acceptable safe cars (MAX_SAFE_CTRI). The false task records an auto whose ctri does not meet your standard. In either case, an appropriate message is displayed, and one is added to the count of safe or unsafe cars. Both the true and false tasks are compound statements.

```
if (ctri <= MAX_SAFE_CTRI) {
    printf("Car #%d: safe\n", auto_id);
    safe = safe + 1;
} else {
    printf("Car #%d: unsafe\n", auto_id);
    unsafe = unsafe + 1;
}
```

If you omit the braces enclosing the compound statements, the if statement would end after the first printf call. The assignment to safe would be translated as an unconditional statement (always executed), and the compiler would mark the keyword else as an error because a statement cannot begin with else.

## Program Style Writing if Statements with Compound True or False Statements

We enclose a compound statement that is a true task or a false task in braces. The placement of the braces is a matter of personal preference. We use the form shown in Example 4.13. Some programmers prefer to type each brace on its own line and to align the braces:

```
if (condition)
{
    true task
}
else
{
    false task
}
```

Some programmers prefer to use braces around all true and false tasks whether compound or not, so that all if statements in a program have a consistent style. We recommend enclosing both the true and the false tasks in braces if either is a compound statement. Whichever style you choose, make sure you apply it consistently.

## Tracing an if Statement

A critical step in program design is to verify that an algorithm or C statement is correct before you spend extensive time coding or debugging it. Often a few extra minutes spent in verifying the correctness of an algorithm saves hours of coding and testing time.

hand trace (desk check) step-by-step simulation of an algorithm's execution

A hand trace, or desk check, is a careful, step-by-step simulation on paper of how the computer executes the algorithm or statement. The results of this simulation should show the effect of each step's execution using data that are relatively easy to process by hand.

### EXAMPLE 4.14

In many programming problems you must order a pair of data values in memory so that the smaller value is stored in one variable (say, x) and the larger value in another (say, y). The if statement in Fig. 4.6 rearranges any two values stored in x and y so that the smaller number is in x and the larger number is in y. If the two numbers are already in the proper order, the compound statement is not executed.

### FIGURE 4.6 if Statement to Order x and y

```
1. if (x > y) { /* Switch x and y */
2.     temp = x; /* Store old x in temp */
3.     x = y; /* Store old y in x */
4.     y = temp; /* Store old x in y */
5. }
```

Variables x, y, and temp should all be the same data type. Although the values of x and y are being switched, an additional variable, temp, is needed to store a copy of one of these values.

Table 4.9 traces the execution of this if statement when x is 12.5 and y is 5.0. The table shows that temp is initially undefined (indicated by ?). Each line of the table shows the part of the if statement is being executed, followed by its effect. If any variable gets a new value, its new value is shown on that line. If no new value is shown, the variable retains its previous value. The last value stored in x is 5.0, and the last value stored in y is 12.5.

The trace in Table 4.9 shows that 5.0 and 12.5 are correctly stored in x and y when the condition is true. To verify that the if statement is correct, you would need to select other data that cause the condition to evaluate to false. Also, you should verify that the statement is correct for special situations. For example, what would happen if x were equal to y? Would the statement still provide the correct result? To complete the hand trace, you would need to show that the algorithm handles this special situation properly.

In tracing each case, you must be careful to execute the statement step-by-step exactly as the computer would execute it. Often programmers assume how a particular step will be executed and don't explicitly test each condition and trace each step. A trace performed in this way is of little value.

### TABLE 4.9 Trace of if Statement

| Statement Part | x | y | temp | Effect |
|---|---|---|---|---|
| `if (x > y) {` | 12.5 | 5.0 | ? | 12.5 > 5.0 is true. |
| `temp = x;` | | | 12.5 | Store old x in temp. |
| `x = y;` | 5.0 | | | Store old y in x. |
| `y = temp;` | | 12.5 | | Store old x in y. |
| `}` | | | | |
