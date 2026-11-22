# EXERCISES FOR SECTION 5.1

# Self-Check

+   1. Choose an appropriate kind of loop from Table 5.1 for solving each of the following problems. Write an algorithm for each problem.

+   a. Calculate the sum of the test scores for a class of 35 students. (Hint: Initialize sum to zero before entering loop.)

+   b. Print weekly paychecks for a list of employees. The following data are to be entered interactively for each employee: ID, hours worked, and hourly pay rate. An ID of zero marks the end of the data.

+   c. Process a data file of Celsius temperatures. Count how many are above 100°C.

# 5.2 Counting Loops and the while Statement

counter-controlled loop (counting loop) (a loop whose required number of iterations can be determined before loop execution begins)

The loop shown in pseudocode below is called a counter-controlled loop (or counting loop) because its repetition is managed by a loop control variable whose value represents a count. A counter-controlled loop follows this general format:

```
Set loop control variable to an initial value of 0.
while loop control variable < final value
...
Increase loop control variable by 1.
```

We use a counter-controlled loop when we can determine prior to loop execution exactly how many loop repetitions will be needed to solve the problem. This number should appear as the final value in the while condition.

# The while Statement

Figure 5.2 shows a program fragment that computes and displays the gross pay for seven employees. The loop body is the compound statement that starts on the third line. The loop body gets an employee's payroll data and computes and displays that employee's pay. After seven weekly pay amounts are displayed, the statement following the loop body executes and displays the message All employees processed.

The three color lines in Fig. 5.2 control the looping process. The first statement

```
count_emp = 0; /* no employees processed yet */
```

stores an initial value of 0 in the variable count_emp, which represents the count of employees processed so far. The next line evaluates the condition count_emp < 7. If the condition is true, the compound statement representing the loop body is executed,