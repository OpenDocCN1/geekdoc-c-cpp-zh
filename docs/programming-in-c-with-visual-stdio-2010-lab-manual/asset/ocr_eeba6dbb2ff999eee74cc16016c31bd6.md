2. In the body of the **for** loop, add a nested **for** loop that iterates through all of the columns in the **matrix2** array. Use an integer variable called **column** as the control variable in this **for** loop. Leave the body of this **for** loop blank.

3. The contents of each cell in the **result** array are calculated by adding the product of each item in the row identified by the row variable in **matrix1** with each item in the column identified by the column variable in **matrix2**. You will require another loop to perform this calculation, and a variable to store the result as this loop calculates it.

In the inner for loop, declare a double variable called **accumulator**, and then initialize it to zero.

4. Add another nested **for** loop after the declaration of the accumulator variable. This loop should iterate through all of the columns in the current row in the **matrix1** array. Use an integer variable called **cell** as the control variable in this **for** loop. Leave the body of this **for** loop blank.

5. In the body of this **for** loop, multiply the value in **matrix1[cell, row]** with the value in **matrix2[column, cell]**, and then add the result to **accumulator**.

6. After the closing brace of the innermost **for** loop, store the value in **accumulator** in the **result** array. The value should be stored in the cell that the column and row variables have identified.

# ▶ Task 4: Display the results and test the application

1. In the **buttonCalculate_Click** method, delete the comment **TODO Task 4 Display the result**. The starter code contains a method called **initializeGrid** that displays the contents of an array in a **Grid** control in the WPF window. Add a statement that calls this method. Specify that the method should use the **grid3 Grid** control to display the contents of the **result** array.

2. Build the solution and correct any errors.

3. Run the application in Debug mode.

4. In the **MainWindow** window, define **Matrix 1** as a 3x2 matrix and define **Matrix 2** as a 3x3 matrix.

Note: The number of rows in the **Matrix 2** matrix is determined by the number of columns in the **Matrix 1** matrix.

5. Specify the values for the cells in the matrices as shown in the following tables.