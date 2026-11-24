6. In the Euclid list box, select Green, in the Stein list box, select Black, in the Orientation box, select Horizontal, and then click Find GCD (2 Integers). The graph should be displayed with the specified colors and direction.

7. Close the GreatestCommonDivisor application:

+   On the Debug menu, click Stop Debugging.

# Exercise 5: Solving Simultaneous Equations (optional)

# Task 1: Open the starter project

1. Open the SimultaneousEquations solution in the E:\Labfiles\Lab 3\Ex5 \Starter folder.

+   a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.

+   b. In the Open Project dialog box, move to the E:\Labfiles\Lab 3\Ex5 \Starter folder, click SimultaneousEquations.sln, and then click Open.

2. Open the MainWindow.xaml file:

+   In Solution Explorer, expand the GaussianElimination project, and then double-click MainWindow.xaml.

This is a different application from the one that the previous exercises have used. It is a WPF application that enables a user to enter the coefficients for four simultaneous equations that contain four variables (w, x, y, and z), and then uses Gaussian Elimination to find a solution for these equations. The results are displayed in the lower part of the screen.

# Task 2: Create methods to copy arrays

1. Open the Gauss.cs file:

+   In Solution Explorer, double-click Gauss.cs.

This file contains a class called Gauss that provides a method called SolveGaussian. This method takes two arrays as parameters:

+   A two-dimensional array of double values containing the coefficients for the variables w, x, y, and z specified by the user for each equation.

+   An array of double values containing the result of each equation specified by the user (the value to the right of the equal sign).