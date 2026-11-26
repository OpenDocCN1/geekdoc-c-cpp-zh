![](bbox=[0.22, 0.06, 0.45, 0.18])

We can demonstrate how OUTER UNION works when used alone and with the keyword CORR. The ALL keyword is not used with OUTER UNION because this operator's default action is to include all rows in output.

# Using the OUTER UNION Operator Alone

Suppose you want to display all rows from both of the tables One and Two, without overlapping columns. The PROC SQL set operation that includes the OUTER UNION operator, the two tables, and the output are shown below: