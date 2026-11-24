16. Examine the value of the line variable. It should now be
x:32525.7639 y:99811.9463\n. This is the data from the second line of
DataFile.txt.

17. In the Immediate window, examine the value of the Text property of the
formattedText TextBlock control again. It should now contain the formatted
results from the first two lines of DataFile.txt.

18. Remove the breakpoint from the end of the while loop.

19. Continue the programming running. The Window_Loaded method should
now run to completion and display the MainWindow window. The TextBlock
control should contain all of the data from DataFile.txt, formatted correctly.

20. Close the MainWindow window, and then return to Visual Studio.

# Exercise 4: Generating Documentation for an Application

In this exercise, you will add XML comments to your application, and use the
Sandcastle tool to generate documentation for the application.

# Scenario

You must ensure that your application is fully documented so that it can be
maintained easily. You decide to add XML comments to the methods that you have
added to the WPF application, and generate a help file.

The main tasks for this exercise are as follows:

+   1. Open the starter project.
+   2. Add XML comments to the application.
+   3. Generate an XML comments file.
+   4. Generate a .chm file.

# Task 1: Open the starter project

+   • In Visual Studio, open the WpfApplication solution located in the
+   E:\Labfiles\Lab 1\Ex4\Starter folder. This solution is a working copy of the
+   solution from Exercise 2.

# Task 2: Add XML comments to the application

+   1. Display the MainWindow.xaml.cs file.