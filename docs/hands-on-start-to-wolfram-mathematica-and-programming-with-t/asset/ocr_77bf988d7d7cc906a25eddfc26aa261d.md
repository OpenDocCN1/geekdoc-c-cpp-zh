If you are a Microsoft Excel user, you might have been thinking that **Sum** would be the name of the command to add up a list of numbers. There is a **Sum** command in the Wolfram Language, but it is used for mathematical summation and requires some parameters to be given for the index. If you already have a list of values, like in the previous example, then **Total** is the command you use to add them up.

Visualize the table of values for \(i^2\), where \(i\) goes from 1 to 5.

```
ListPlot[Table[i^2, {i, 1, 5}]]
```

![](bbox=[0.155, 0.33, 0.53, 0.5])

Calculate the indefinite integral of sin(x) with respect to x.

```
Integrate[Sin[x], x]
```

-Cos[x]

Use free-form input to calculate the indefinite integral of sin(x) with respect to x.

![](bbox=[0.14, 0.685, 0.36, 0.75])

-Cos[x]

Define a variable **mat1**, which is a list of three sublists, and end the statement with a semicolon to suppress the output.

```
mat1 = {{1, 2, 3}, {3, 5, 7}, {4, 6, 8}};
```