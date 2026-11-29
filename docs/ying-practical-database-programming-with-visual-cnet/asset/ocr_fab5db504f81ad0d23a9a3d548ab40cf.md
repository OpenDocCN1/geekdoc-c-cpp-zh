+   B. Then we set the SelectedIndex value to 0, which means that the first faculty name that has an index value 0 has been selected as a default name as the project runs.

+   C. This instruction is very important, and the purpose of this coding is to call the Select button's Click method to perform an SQL SELECT command, which is equivalent to clicking on the Select button by the user as the project runs. The reason we add this code is: The FillByFacultyName() method will not be called and the related faculty information cannot be reflected in five labels in the FacultyForm window when this Select button is clicked for the first time as the FacultyForm is loaded and opened without this instruction. In other words, in the first time the FacultyForm runs, you have to run this instruction to trigger the Select button to perform an SQL SELECT command to retrieve back the information and display it for the default selected faculty in this form.

+   D. Two methods, TableAdapter and LINQ, are added into the ComboMethod ComboBox to allow users to select either one to perform the data query. Similarly, the first method, TableAdapter, is selected as the default method by setting up the SelectedIndex property of the ComboMethod to zero.

Another point to note is that we do not need to load and fill the Faculty table by using the default coding that is created and added by the system as this method is added into this project; therefore we have already deleted that code.

Now we need to do the coding for the Select Button Click method to perform the data query using the SQL SELECT method.

Click on the View Designer button to open the Faculty graphical user interface. On the opened Faculty form, double-click on the Select button to open this method, then enter the codes shown in Figure 5.53 into this method.

Let's see how this piece of code works.

+   A. First, we need to clean up the Faculty table in the DataSet before it can be filled by setting the ClearBeforeFill property to True.

+   B. Next, we need to call a user-defined method FindName(), which will be developed in Section 5.13, to identify and display the selected faculty image in the faculty PictureBox control.

![](bbox=[0.206, 0.65, 0.903, 0.92])

Figure 5.53 Coding for the Select button Click method.