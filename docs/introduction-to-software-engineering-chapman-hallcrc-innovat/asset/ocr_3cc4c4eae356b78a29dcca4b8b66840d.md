![](bbox=[0.19, 0.08, 0.8, 0.26])

FIGURE 2.2 A scatter diagram showing the relationship between project size and duration in months for the experience database of Table 2.1.

are determined from the equations

```
m = [ n (\sum x_i y_i) - (\sum x_i)(\sum y_i) ] / [ n \sum x_i^2 - (\sum x_i)^2 ]
```

and

```
b = [ n \sum (y_i) \sum (x_i^2) - \sum (x_i) \sum (x_i y_i) ] / [ n \sum (x_i)^2 - (\sum x_i)^2 ]
```

These coefficients can be calculated using the built-in formula named LINEST in Microsoft Excel. The name of the function reflects that the line computed by this formula is called the linear regression line or the "least squares fit" to the data.

In the example illustrated in Figure 2.2, the values of m and b are approximately 0.002 and 1.84, respectively, and the equation of the line is

```
y = 0.002x + 1.84
```

This formula gives an approximation to the number of months needed for a typical project within the organization of any particular size. This implies that a project of size 15,000 LOC would take approximately 32 months. (This is clearly an inefficient software development process!)

One commonly used approach to software estimation is based on the COCOMO developed by Boehm (1981) in his important book Software Engineering Economics. There are several other commonly used methodologies used for cost estimation: SEER and SLIM, both of which are embedded within complete suites of tools used for project management. For simplicity, we will not discuss them in this book.

Boehm suggests the use of a set of two formulas to compute the amount of effort (measured in person-months) and the time needed for completion of the project (measured in months). Boehm's formulas use data collected from an experience base that is a large collection of software projects in many different application domains.