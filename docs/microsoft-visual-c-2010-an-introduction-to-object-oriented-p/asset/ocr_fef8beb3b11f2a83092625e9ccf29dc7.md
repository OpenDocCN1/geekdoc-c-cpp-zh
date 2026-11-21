# # Avoiding Common Errors When Making Decisions

New programmers frequently make errors when they first learn to make decisions. As you have seen, the most frequent errors include the following:

+   - Using the assignment operator (=) instead of the comparison operator (==) when testing for equality
+   - Inserting a semicolon after the Boolean expression in an if statement instead of using it after the entire statement is completed
+   - Failing to block a set of statements with curly braces when several statements depend on the if or the else statement
+   - Failing to include a complete Boolean expression on each side of an && or || operator in an if statement

In this section, you will learn to avoid other types of errors with if statements. Programmers often make errors at the following times:

+   - When performing a range check incorrectly or inefficiently
+   - When using the wrong operator with && and ||
+   - Using ! incorrectly

# ## Performing Accurate and Efficient Range Checks

When new programmers must make a range check, they often introduce incorrect or inefficient code into their programs. A range check is a series of if statements that determine whether a value falls within a specified range. Consider a situation in which salespeople can receive one of three possible commission rates based on their sales. For example, a sale totaling $1000 or more earns the salesperson an 8% commission, a sale totaling $500 through $999 earns 6% of the sale amount, and any sale totaling $499 or less earns 5%. Using three separate if statements to test single Boolean expressions might result in some incorrect commission assignments. For example, examine the following code:

```
if(saleAmount >= 1000)
commissionRate = 0.08;
if(saleAmount > 500)
commissionRate = 0.06;
if(saleAmount <= 499)
commissionRate = 0.05;
```

![](bbox=[0.45, 0.83, 0.7, 0.93])