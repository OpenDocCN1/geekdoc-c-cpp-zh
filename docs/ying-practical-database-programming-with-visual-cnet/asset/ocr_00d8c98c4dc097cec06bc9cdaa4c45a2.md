• The SQL Client can be downloaded and installed on your local computer free of charge. You can install both SQL Server and Client on your local computer to develop professional data-driven applications to connect to your SQL Server database easily.

# 5.19.2 Query Data Using General Runtime Objects

Now we need to create a Visual C# 2008 project named SQLSelectRTObject with five form windows: LogIn, Selection, Faculty, Course, and Student. Because this project and the project developed in the last section are very similar, AccessSelectRTObject, you do not need to redevelop all coding for this one. You do need to create a new project named SQLSelectRTObject and add all four forms (except the LogIn) from the last project to this one by using Project|Add Existing Item menu. The reason we did not include the LogIn form for this form-adding operation is that we want to modify the default Form1 in this new project to make it our LogIn form. Otherwise it would be tough and complicated if you delete the default Form1 and add the LogIn form into this new project since the default Form1 works as a start form and some default codes related to it have been created by the system. You need to do some modifications for those codes if you did that deletion. The important differences between these two projects that are connected to the different databases are:

+   • The namespace for each form object
+   • The Data Provider-dependent objects, including the connection string

To save time, in this section we only emphasize the different codes that exist between this project and those for in the last one. Now let’s create a new Windows-based Visual C# 2008 project and name it SQLSelectRTObject.

Open the default Form1 window from the Solution Explorer window and perform the opening operations to this form:

+   1. Change the name of the Form File object from Form1.cs to LogIn Forms.
+   2. Click on Yes on the MessageBox to allow the Visual C# to rename all references of this form object.
+   3. Change the name of the Form window object from Form1 to LogInForm.

Now we need to modify the LoginForm by copying all controls from the LogInForm in the project AccessSelectRTObject and pasting them into the LogInForm in our new project SQLSelectRTObject. To do that, open the Login form window from the project AccessSelectRTObject we developed in the last section, go to Edit|Copy All to select all controls on that form, and then go to Edit|Copy to copy all of them. Now return to the LoginForm window in our new project SQLSelectRTObject. Go to Edit|Paste to paste all copied controls to this form window.

Next we need to add the other four forms into our new project. To do that, click on the Project menu item and then the Add Existing Item; browse to the AccessSelectRTObject project folder. Press and hold the Ctrl key on your keyboard and click on the other four forms one by one: SelectionForm.cs, FacultyForm.cs, CourseForm.cs, and StudentForm.cs. Click on the Add button to add these forms into our current project.