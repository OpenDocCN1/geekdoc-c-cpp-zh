The second node shows you the target database model. By expanding the underlying nodes you can see what parts of the database tables, views, and stored procedures have been imported into the model.

The EDM Browser enables you to do the following:

+   - Clicking on an item in the Entity Model Browser makes it active in the Properties window and the Entity Mapping Details View window. You can use these windows to modify the properties or entity mappings.
+   - Create a function to import a stored procedure.
+   - Update the SSDL information from the database.

The Entity Model Browser opens when the ADO.NET 3.5 EDM Designer is opened. If the Entity Model Browser is not visible, right-click on the main design surface and select Show Entity Model Browser.

# 3.4.8.2 Using ADO.NET 3.5 Entity Data Model Wizard

In this section, we will use a project example to illustrate how to use the EDM Wizard to develop a data-driven application to connect to our database, to create entity classes, to set up associations between entities, and to set up mapping relationships between entities and data tables in our database. Creating applications using the EDM can be significantly simplified by using the ADO.NET EDM item template and the EDM Wizard.

This section steps you through the following tasks:

+   - Create a new Visual C# Windows-based application.
+   - Use the EDM Wizard to select a data source and generate an EDM from our CSE_DEPT database.
+   - Use the entities in this application.

Let's begin with creating a new Visual C# Windows-Based project named EDModel.

# 3.4.8.2.1 Create New Visual C# Windows-Based Project

Open Visual Studio .NET 2008 and select File|New|Project items to create a new project. Select the Visual C# as the project type and Windows Forms Applications as the Template for this new project. Enter EDModel into the Name box and select any folder as the Location to save this project; then click the OK button to create this project. Perform the following operations to change the properties of this new project:

+   1. Change the file object's name from Form1.cs to EDModel Form.cs.
+   2. Change the Windows Form object's name from Form1 to EDModelForm.
+   3. Change the content of the Text property of the Windows Form object from Form1 to Entity Data Model Form.
+   4. Change the StartPosition property of the form window to CenterScreen.
+   5. Add a Button control to the form window and name this button as cmdShow and set its Text property to 'Show Faculty'. Set its Font property to Bold–12.
+   6. Add a Listbox control to the form window and name it as FacultyList. Set its Font property to Bold–10.

Your finished EDModelForm window should match the one shown in Figure 3.21.