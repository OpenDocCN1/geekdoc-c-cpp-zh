This array can be thought of as three sets of five rows, with each row containing eight elements. The array might be used to store the prices of seats in an auditorium, where there are eight seats in a row, five rows in a section, and a total of three sections.

Figure 18 illustrates the concept of a three-dimensional array as “pages” of two-dimensional arrays.

![](bbox=[0.15, 0.21, 0.88, 0.38])

Arrays with more than three dimensions are difficult to visualize, but can be useful in some programming problems. For example, in a factory warehouse where cases of widgets are stacked on pallets, an array with four dimensions could be used to store a part number for each widget. The four subscripts of each element could represent the pallet number, case number, row number, and column number of each widget. Similarly, an array with five dimensions could be used if there were multiple warehouses.

> **NOTE:** When writing functions that accept multi-dimensional arrays as arguments, all but the first dimension must be explicitly stated in the parameter list.

# Checkpoint

+   19. Define a two-dimensional array of ints named grades. It should have 30 rows and 10 columns.
+   
+   20. How many elements are in the following array?
+      `double sales[6][4];`
+   
+   21. Write a statement that assigns the value 56893.12 to the first column of the first row of the array defined in Question 20.
+   
+   22. Write a statement that displays the contents of the last column of the last row of the array defined in Question 20.

23. Define a two-dimensional array named settings large enough to hold the table of data below. Initialize the array with the values in the table.

| 12 | 24 | 32 | 21 | 42 |
|---|---|---|---|---|
| 14 | 67 | 87 | 65 | 90 |
| 19 | 1 | 24 | 12 | 8 |