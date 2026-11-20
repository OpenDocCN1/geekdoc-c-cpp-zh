The arrays you'll make in this chapter are similar to a scoreboard. They let you organize your data in rows and columns.

When you complete this chapter, you'll understand 2D and other higher-dimensional arrays and you'll be able to use them to build new types of applications, including a treasure hunting game!

# Two-Dimensional Arrays

A 2D array has two dimensions: rows and columns. You can think of a 2D array as a table. For example, Figure 17-2 shows a 2D array named score that stores a student's test scores in different subjects.

![](bbox=[0.25, 0.28, 0.78, 0.43])

Figure 17-2: A pictorial view of a 2D array

The first row contains math test scores. The second row records the science test scores, the next row stores English scores, and so on. This 2D arrangement of elements is also referred to as a matrix (the plural is matrices). But this matrix won't teach you slow-motion Kung Fu!

To access the individual elements of a matrix, you need two indices: one for the rows and the other for the columns. Here are some examples:

```
score[1][1] = 95 ' row 1, col 1
score[1][2] = 87 ' row 1, col 2
score[2][1] = 80 ' row 2, col 1
score[2][3] = 92 ' row 2, col 3
```

The two indices in the square brackets make score a doubly subscripted variable. The first index is the row number, and the second index is the column number.

As with one-dimensional arrays, the index of each dimension can be a number or a string. Also, the values stored in the matrix can be numbers, strings, or other identifiers returned by objects in the Small Basic library. Let's look at a couple of simple examples of 2D arrays.