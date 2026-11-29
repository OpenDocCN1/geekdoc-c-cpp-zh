![](bbox=[0.106, 0.102, 0.592, 0.392])

Figure 5.23 Student form.

+   - Make the Select button the default button by selecting this button from the AcceptButton property of the form.
+   - Select the CenterScreen as the StartPosition property of the form.
+   - Set the BorderStyle property of the ListBox control, CourseList, to FixedSingle.

Also in this Student form, we use TextBoxes to replace Labels to bind and display the student's information. The courses taken by the student are reflected and displayed in a ListBox control, CourseList.

Your finished Student form should match the one shown in Figure 5.23. Go to the FileSave All menu item to save all forms we developed and built into these sections. Next we need to select and add our desired data source to this project and connect our project with our database to perform the data query operations.

# 5.4 ADD AND UTILIZE VISUAL STUDIO.NET WIZARDS AND DESIGN TOOLS

After the graphical user interfaces are created, we need to add a data source to this new project and set up a connection between our project and the database. In Section 5.2.2, we discussed in detail about how to add a new data source and how to configure it. In this section, we will illustrate these with the real Visual C# 2008 project, SelectWizard, we created in the last section.

# 5.4.1 Add and Configure a New Data Source

Open the project SelectWizard if it is not opened and select the LogIn form window. Go to Data|Show Data Sources menu item to open the Data Source window. Currently, this window is blank since we have not added and connected any data source to this project.