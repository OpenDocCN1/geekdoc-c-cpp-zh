![](bbox=[0.203, 0.123, 0.893, 0.403])

FIGURE 8-13 Two-dimensional array sales

# Accessing Array Components

To access the components of a two-dimensional array, you need a pair of indices: one for the row position (which occurs first) and one for the column position (which occurs second).

The syntax to access a component of a two-dimensional array is:

```
arrayName[indexExp1][indexExp2]
```

wherein indexExp1 and indexExp2 are expressions yielding nonnegative integer values. indexExp1 specifies the row position; indexExp2 specifies the column position.

The statement:

```
sales[5][3] = 25.75;
```

stores 25.75 into row number 5 and column number 3 (that is, the sixth row and the fourth column) of the array sales (see Figure 8-14).