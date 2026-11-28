# Tutorial 11-3: Creating the Products Application and Using a Details View

![](bbox=[0.09, 0.15, 0.18, 0.27])

+   Step 1: Start Visual Studio. Create a new Windows Forms Application project named Products.

+   Step 2: Change the Form1 form's Text property to Products.

+   Step 3: Click Project on the Visual Studio menu bar and then click Add New Data Source.... You should see the Data Source Configuration Wizard, as shown in Figure 11-36. Make sure Database is selected and then click Next >.

# Figure 11-36 The Data Source Configuration Wizard—Choose a Data Source Type

![](bbox=[0.22, 0.305, 0.83, 0.68])

+   Step 4: The window now appears as shown in Figure 11-37. Make sure Dataset is selected, and click Next >.

+   Step 5: The window now appears as shown in Figure 11-38. In this window you are asked to choose a data connection. Because you have not previously created any data connections in this project, none are available for you to choose from. So, you will have to Create a new data connection. Click the New Connection button.

+   Step 6: You see the Add Connection dialog box, as shown in Figure 11-39. Perform the following:
+   • Look carefully at the selected data source. Make sure Microsoft SQL Server Database File (SqlClient) is selected. If not, click the Change . . . button and select Microsoft SQL Server Database File.
+   • As indicated in the figure, click the Browse . . . button. Navigate to the Chap11 folder in the Student Sample Programs and select the ProductDB.mdf file.