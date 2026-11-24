+   2. Examine the user interface that the MainWindow window defines.

The user interface contains three Grid controls, three ComboBox controls, and a Button control.

When the application runs, the first Grid control, labeled Matrix 1, represents the first matrix, and the second Grid control, labeled Matrix 2, represents the second matrix. The user can specify the dimensions of the matrices by using the ComboBox controls, and then enter data into each cell in them. There are several rules that govern the compatibility of matrices to be multiplied together, and Matrix 2 is automatically configured to have an appropriate number of rows based on the number of columns in Matrix 1.

When the user clicks the Calculate button, Matrix 1 and Matrix 2 are multiplied together, and the result is displayed in the Grid control labeled Result Matrix. The dimensions of the result are determined by the shapes of Matrix 1 and Matrix 2.

The following screen shot shows the completed application running. The user has multiplied a 2x3 matrix with a 3x2 matrix, and the result is a 3x3 matrix.

![](bbox=[0.245, 0.468, 0.825, 0.888])