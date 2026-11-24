All operators will perform error-checking to ensure that the matrices are compatible.

To add matrices, you add each element in one matrix to the corresponding element in the other. To add two matrices, y and z, you calculate each element x[a, b] in the result matrix by adding element y[a, b] to z[a, b]. Subtracting matrices is similar; for each element x[a, b] in the result matrix, calculate y[a, b] - z[a, b].

To multiply matrices, you calculate the sum of the products of the values in each row in one matrix and the values in each column in the other. To calculate each element x[a, b] in the result matrix, you must calculate the sum of the products of every value in row a in the first matrix with every value in column b in the second matrix. For example, to calculate the value placed at x[3,2] in the result matrix, you calculate the sum of the products of every value in row 3 in the first matrix with every value in column 2 in the second matrix.

# Exercise 1: Defining the Matrix and MatrixNotCompatibleException Types

# Scenario

In this exercise, you will define a Matrix class to represent a matrix. You will add an indexer to the class to enable access to individual data items in the matrix, and you will override the ToString method to return a formatted string that represents the matrix. You will also define a MatrixNotCompatibleException exception class. The MatrixNotCompatibleException class will be used when an operator is applied to two matrices that are incompatible; for example, because they are not the same size. The MatrixNotCompatibleException class will include fields exposed as read-only properties to reference the matrices on which the operation was performed. The fields will be set by using a constructor.

The main tasks for this exercise are as follows:

+   1. Open the starter project.
+   2. Create a Matrix class.
+   3. Create a MatrixNotCompatibleException exception class.

# Task 1: Open the starter project

+   1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
+   2. Open Visual Studio 2010.