```
SOFTWARE MAINTENANCE CASE STUDY: Incorrect Output

Input loan amount, interest rate, and number of years.
An interest rate of less than 0.25 is assumed to be
a decimal rather than a percent.

3000
0.068 2
Loan: 3000.00
Interest rate: 6.80%
Number of years: 2
Monthly payment: 134.05
```

+   **QUICK CHECK**
+   
+   5.3.1 Write an If...Then-Else statement that uses the test from Question 5.2.2 to output either "Above freezing."
+   or "Freezing or below." (pp. 193–195)
+   
+   5.3.2 Why must we provide code for both actions of an if statement? (p. 192)
+   
+   5.3.3 What data type must the expression in parentheses of an if statement evaluate to? (p. 193)

# ## 5.4 Nested If Statements

There are no restrictions on what the statements in an If can be. Therefore, an If within an If is okay. In fact, an If within an If within an If is legal. The only limitation here is that people cannot follow a structure that is too involved, and readability is one of the hallmarks of a good program.

When we place an If within an If, we are creating a nested control structure. Control structures nest much like mixing bowls do, with smaller ones tucked inside larger ones. Here's an example, written in pseudocode:

```
If today is Saturday or Sunday
    If it is raining
        Sleep late
    ELSE
        Get up and go outside
ELSE
    Go to work
```

In general, any problem that involves a multiway branch (more than two alternative courses of action) can be coded using nested If statements. For example, to print out the name of a month given its number, we could use a sequence of If statements (unnested):

```
if (month == 1)
    cout << "January";
if (month == 2)
    cout << "February";
```