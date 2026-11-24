# # Exercise 3: Multiplying Matrices

# ## Task 1: Open the MatrixMultiplication project and examine the starter code

+   1. Open the MatrixMultiplication project located in the E:\Labfiles\Lab 2\Ex3\Starter folder:
+      a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
+      b. In the Open Project dialog box, move to the E:\Labfiles\Lab 2\Ex3\Starter folder.
+      c. Click MatrixMultiplication.sln, and then click Open.

+   2. Examine the user interface that the MainWindow window defines:
+      * In Solution Explorer, double-click MainWindow.xaml.

The user interface contains three Grid controls, three Combo Box controls, and a Button control.

When the application runs, the first Grid control, labeled Matrix 1, represents the first matrix, and the second Grid control, labeled Matrix 2, represents the second matrix. The user can specify the dimensions of the matrices by using the ComboBox controls, and then enter data into each cell in them. There are several rules that govern the compatibility of matrices to be multiplied together, and Matrix 2 is automatically configured to have an appropriate number of rows based on the number of columns in Matrix 1.

When the user clicks the Calculate button, Matrix 1 and Matrix 2 are multiplied together, and the result is displayed in the Grid control labeled Result Matrix. The dimensions of the result are determined by the shapes of Matrix 1 and Matrix 2.

The following screen shot shows the completed application running. The user has multiplied a 2x3 matrix with a 3x2 matrix, and the result is a 3x3 matrix.