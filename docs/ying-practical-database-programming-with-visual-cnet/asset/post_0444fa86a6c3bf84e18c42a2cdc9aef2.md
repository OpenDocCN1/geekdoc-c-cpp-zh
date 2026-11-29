
## 6.5 GENERAL RUNTIME OBJECTS METHOD

We provided a very detailed introduction and discussion about the runtime objects method in Section 5.17 in Chapter 5. Refer to that section to get more detailed information about this method. For your convenience, we highlight some important points and general methodology of this method as well as some key points in using this method to perform the data actions against the databases.

As you know, ADO.NET provides different classes to help users develop professional data-driven applications by using different methods to perform specific data actions such as inserting data, updating data, and deleting data. For data insertion, two popular methods are widely applied:

- 1. Add new rows into the desired data table in the DataSet, and then call the DataAdapter.Update() method to update the new added records from the table in the DataSet to the table in the database.
- 2. Build the INSERT command using the Command object, and then call the command's ExecuteNonQuery() method to insert new records into the database. Or you can assign the built command object to the InsertCommand property of the DataAdapter and call the ExecuteNonQuery() method from the InsertCommand property.

The first method is to use the so-called DataSet-DataAdapter method to build a data-driven application. DataSet and DataTable classes can have different roles when they are implemented in a real application. Multiple DataTables can be embedded into a DataSet, and each table can be filled, inserted, updated, and deleted by using the different properties of a DataAdapter such as the SelectCommand, InsertCommand, UpdateCommand, or DeleteCommand when the DataAdapter's Update() method is executed. The DataAdapter will perform the associated operations based on the modifications you made for each table in the DataSet. For example, if you add new rows into a table in the DataSet, then you call this DataAdapter's Update() method. This method will perform an InsertCommand based on your modifications. The DeleteCommand will be executed if you delete rows from the table in the DataSet and call this Update() method. This method is relatively simple since you do not need to call some specific methods such as the ExecuteNonQuery() to complete these data queries. But this simplicity brings some limitations for your applications. For instance, you cannot access different data tables individually to perform multiple specific data operations. This method is very similar to the second method we discussed in Part I, so we will not discuss this further here.

The second method allows you to use each object individually, which means that you do not have to use the DataAdapter to access the Command object, or use the DataTable with DataSet together. This provides more flexibility. In this method, no DataAdapter or DataSet is needed, and you only need to create a new Command object with a new Connection object. Then build a query statement and attach some useful parameter into that query for the new created Command object. You can insert data into any data table by calling the ExecuteNonQuery() method that belongs to the Command class. We will concentrate on this method in this part.

In this section, we provide three sample projects named SQLInsertRTObject, AccInsertRTObject, and OracleInsertRTObject to illustrate how to insert new records into three different databases using the runtime objects method. Because of the coding similarity between these three databases, we will concentrate on inserting data to the SQL Server database using the SQLInsertRTObject project first. Then we will illustrate the coding differences between these databases by using the real codes for the two other sample projects.

Now let's first develop the sample project SQLInsertRTObject to insert data into the SQL Server database using the runtime objects method. Recall that in sections 5.18.3 to 5.18.5 in Chapter 5, we discussed how to select data for the Faculty, Course, and Student Form windows using the runtime objects method. For the Faculty Form, a regular runtime selecting query is performed, and for the Course Form, a runtime joined-table selecting query is developed. For the Student table, the stored procedures were used to perform the runtime data query.

We will concentrate on inserting data to the Faculty table from the Faculty Form window using the runtime object method in this part. To avoid duplication of the coding, we will modify an existing project named SQLSelectRTObject we developed in Chapter 5 to create our new project SQLInsertRTObject used in this section.

## 6.6 INSERT DATA INTO SQL SERVER DATABASE USING RUNTIME OBJECTS METHOD

Open Windows Explorer and create a new folder Chapter 6 if you have not done that, and then browse to the folder DBProjects\Chapter 5 located at the accompanying ftp site (See Chapter 1). Then copy the project SQLSelectRTObject to our new folder C:\Chapter 6. Change the names of the solution and the project from SQLSelectRTObject to SQLInsertRTObject. Change the project file name from SQLSelectRTObject.csproj to SQLInsertRTObject.csproj. Double-click on the SQLInsertRTObject.csproj to open this project.

On the opened project, perform the following modifications to get our desired project:

- Go to Project|SQLInsertRTObject Properties menu item to open the project's property window. Change the Assembly name from SQLSelectRTObject to SQLInsertRTObject and the Default namespace from SQLSelectRTObject to SQLInsertRTObject, respectively.
- Click on the Assembly Information button to open the Assembly Information dialog box and change the Title and the Product to SQLInsertRTObject. Click on OK to close this dialog box.

Go to the File|Save All to save those modifications. Now we are ready to develop our graphic user interfaces based on our new project SQLInsertRTObject. To insert data into the Faculty data table, we need to add one more Windows Form as the user interface into this new project.

### 6.6.1 Add Inserting Data Form Window: Insert Faculty Form

The function of the Insert Faculty Form is as follows: As the project runs, after the user has successfully finished the login process and selected the Faculty Information from the Selection Form, the Faculty Form window will be displayed. When the user clicks on the Insert button, the Insert Faculty Form window will appear. This form allows users to insert data into the Faculty data table in the database using the runtime objects method. The form also allows users to enter all pieces of information into the appropriate text-boxes for the new inserted faculty. By clicking the Insert button, a new faculty record is inserted into the database. However, if the user wants to reenter those pieces of information before finishing this insertion, the Cancel button can be used and all pieces of information entered will be erased. The Back button is used to allow users to return to the Faculty Form to perform the validation to confirm that the data insertion is successful.

Go to the Project|Add Windows Form menu item to open the Add New Item dialog box. Keep the default Templates, Windows Form, selected and enter the Insert Faculty Form.cs into the Name box as the name for this new form. Then click the Add button to add this form into our project.

To save time and space, we can copy all controls on this Faculty Form from the project InsertWizard Project we developed in this chapter. Open that project from the folder DBProjects\Chapter 6 located at the accompanying ftp site (See Chapter 1), and open the Insert Faculty Form window. Then go to the Edit|Select All menu item to select all controls on that form window. Go to the Edit|Copy menu item to copy those items. Now open our newly created project SQLInsertRTObject and our new form Insert Faculty Form window, enlarge it an appropriate size, and go to the Edit|Paste menu item to paste those controls into this form. Note that the project InsertWizard is developed using the Visual Studio.NET design tools and wizards, so some objects related to those design tools and wizards such as the Data BindingSource will be added into this form as you paste those controls. Because we don't need those objects in this runtime objects method, just delete all of them from our new Insert Faculty Form window. To do that, right-click on FacultyBindingSource from the bottom of this form window and select the Delete item from the pop-up menu to remove it.

In addition to removing the components related to the design tools and wizards, you also need to perform the following modifications to this form:

- Remove the combobox control ComboMethod from this form since we only use one method, the ExecuteNonQuery method of the Command class, to perform this runtime data insertion.
- Remove the Select button from this form since we will not perform the data validation until we click the Back button to return to the Faculty Form window. In other words, the data validation is performed in the Faculty Form.
- Make sure the following properties of the form are set up:
  - Name: InsertFacultyForm
  - Text: CSE DEPT Insert Faculty Form
  - AcceptButton: cmdInsert (select the Insert button as the default button)
  - StartPosition: CenterScreen (locate the form in the center of the screen)

Your finished form window, Insert Faculty Form, is shown in Figure 6.42.

The detailed descriptions of the function of each control on this form can be found in Section 6.2.3 in this chapter. Simply speaking, the Faculty Photo checkbox is used to control both the Photo Name and the Photo Location textboxes to allow users to select the newly inserted faculty's photo. The Faculty ID textbox is a key textbox since the Insert button will be enabled if this textbox's content is changed, which means that a new faculty will be inserted. The Cancel button enables users to clean up the contents of all textboxes (except the Faculty ID) to return the faculty information. A new faculty record will be inserted into the database as the Insert button is clicked.

Our graphical user interface design is done. Next let's modify the codes for the copied project to make them match our new project.
