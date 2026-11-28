# Tutorial 5-7:
Calculating a Running Total

VideoNote
Tutorial 5-7:
Calculating a
Running
Total

In this tutorial, you complete the Total Sales application that is found in the Chap05 folder of this book's Student Sample Programs. The application's form is already been created and is shown in Figure 5-40. The application also has an accompanying text file named Sales.txt that is stored in the bin\Debug folder, under the project folder. The Sales.txt file contains the amounts shown in Figure 5-41.

# Figure 5-40 The Total Sales application's form

![](bbox=[0.365, 0.285, 0.635, 0.445])

# Figure 5-41 Contents of the Sales.txt file

![](bbox=[0.375, 0.505, 0.685, 0.705])

When the completed application runs and the user clicks the Read Sales & Calculate Total button, the application calculates the total of the values in the Sales.txt file and displays the total in the totalLabel control.

+   **Step 1:** Start Visual Studio. Open the project named Total Sales in the Chap05 folder of this book's Student Sample Programs.

+   **Step 2:** Open the Form1's code in the code editor. Insert the using System.IO; directive shown in line 10 of Program 5-7 at the end of this tutorial.

+   **Step 3:** Open the Form1 form in the Designer. The form is shown, along with the names of the important controls, in Figure 5-40. Double-click the calculateButton control. This opens the code editor, and you will see an empty event handler named calculateButton_Click. Complete the calculateButton_Click