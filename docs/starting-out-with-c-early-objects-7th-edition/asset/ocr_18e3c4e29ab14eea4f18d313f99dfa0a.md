This figure shows an array of test scores that has three rows and four columns.

Notice that the three rows are numbered 0 through 2 and the four columns are numbered 0 through 3. There are a total of 12 elements in the array.

# Figure 8-14

| | Column 0 | Column 1 | Column 2 | Column 3 |
|---|---|---|---|---|
| Row 0 | score[0][0] | score[0][1] | score[0][2] | score[0][3] |
| Row 1 | score[1][0] | score[1][1] | score[1][2] | score[1][3] |
| Row 2 | score[2][0] | score[2][1] | score[2][2] | score[2][3] |

To define a two-dimensional array, two size declarators are required: the first one is for the number of rows and the second one is for the number of columns. Here is an example definition of a two-dimensional array with three rows and four columns:

```
double score[3][4];
```

![](bbox=[0.03, 0.63, 0.3, 0.71])

Notice that each number is enclosed in its own set of brackets.

For processing the information in a two-dimensional array, each element has two subscripts: one for its row and another for its column. In the score array, the elements in row 0 are referenced as

```
score[0][0]
score[0][1]
score[0][2]
score[0][3]
```

The elements in row 1 are