If you omit the braces enclosing the compound statements, the if statement would end after the first printf call. The assignment to safe would be translated as an unconditional statement (always executed), and the compiler would mark the keyword else as an error because a statement cannot begin with else.

# Program Style Writing if Statements with Compound True or False Statements

We enclose a compound statement that is a true task or a false task in braces. The placement of the braces is a matter of personal preference. We use the form shown in Example 4.13. Some programmers prefer to type each brace on its own line and to align the braces:

```
if (condition):
{
    true task
}
else
{
    false task
}
```

Some programmers prefer to use braces around all true and false tasks whether compound or not, so that all if statements in a program have a consistent style. We recommend enclosing both the true and the false tasks in braces if either is a compound statement. Whichever style you choose, make sure you apply it consistently.

# Tracing an if Statement

A critical step in program design is to verify that an algorithm or C statement is correct before you spend extensive time coding or debugging it. Often a few extra minutes spent in verifying the correctness of an algorithm saves hours of coding and testing time.

hand trace (desk check) step-by-step simulation of an algorithm's execution

A hand trace, or desk check, is a careful, step-by-step simulation on paper of how the computer executes the algorithm or statement. The results of this simulation should show the effect of each step's execution using data that are relatively easy to process by hand.

# EXAMPLE 4.14

In many programming problems you must order a pair of data values in memory so that the smaller value is stored in one variable (say, x) and the larger value in another (say, y). The if statement in Fig. 4.6 rearranges any two values stored in