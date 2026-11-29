GridForm window. For each column you drag, an individual data-bound control is created on the GridForm, accompanied by an appropriately titled label control. When you run this project, the first record with the specified columns will be retrieved and displayed on the form, and you can scan all records by clicking the forward arrow.

Well, the DataGridView is a powerful tool and allows users to view all data from a table. But generally we do not want to perform this kind of data view as a in-line SQL statement did. The so-called in-line SQL statement must be already defined in full before your project runs. In other words, you cannot add any parameter into the query statement after your project runs, and all query parameters must be defined before your project runs. But running SQL statements dynamically is a very popular style for today's database operations, and in the following sections we will implement this technology and the LINQ method to perform the data query from our five tables in the database CSE_DEPT.mdf with the project SelectWizard.

# 5.6 USE DATASET DESIGNER TO EDIT THE STRUCTURE OF DATASET

After a new data source is added into a new project, the next step is to edit the DataSet structure based on your applications if you want to develop a dynamic SQL statement. The following DataSet structures can be edited by using the DataSet Designer:

+   - Build user-defined query in an SQL statement format.

+   - Modify the method of the TableAdapter to match the users' preference.

Now let's begin to develop a dynamic SQL statement or a user-defined query with a real example. We still use the sample project SelectWizard developed in the previous sections. We start from the Login table.

Open the Data Source window and right-click any place inside the window, and select Edit DataSet with Designer to open the DataSet Design Wizard. Locate the Login table and right-click on the last line, in which two methods—Fill() and GetData()—are displayed, and select the AddQuery item from the pop-up menu. Of course, you can select other items such as Configure to modify an existing query. But right now we do not want to configure any existing query; instead we just want to add a new query to perform our specified data query.

On the opened TableAdapter Configuration Wizard, click on the Query Builder button to open the Query Builder window to build our desired dynamic query. The opened Query Builder window is shown in Figure 5.33.

Query Builder provides a graphical user interface (GUI) for creating SQL queries, and it is composed of graphical panes and test panes. The top two panes are graphical panes and the third pane is the text pane. You can select desired columns from the top graphical pane, and each column you select will be added into the second graphical pane. By using the second graphical pane, you can install desired criteria to build user-defined queries. The query you built will be translated and presented by a real SQL statement in the text pane.

By default, all columns in the Login table are selected in the top graphical pane. You can decide which column you want to query by checking the associated checkbox in front of each column. In this application, we prefer to select all columns from the top graphical