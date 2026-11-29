
![](img/11be9e4dde15044cb2e8250d8afd8922_310_0.png)

Figure 5.50 Expansion for data binding.

- 1. Select the TitleLabel by clicking on it; then go to the DataBindings property, select the Text item, and click on the drop-down arrow. Expand the following items:
  - Other Data Sources
  - Project Data Sources
  - CSE_DEPTDataSet
  - Faculty

- Then select the title column from the Faculty table by clicking on it. In this way, we finish the binding between the label control TitleLabel on the Faculty form and the title column in the Faculty table. As soon as this data binding is finished, immediately you can find that three instances are created and displayed under the form: CSE_DEPTDataSet, FacultyBindingSource, and facultyTableAdapter.

- 2. Continue to select the next label from the Faculty Information GroupBox, which is the OfficeLabel, go to the DataBindings property and then select the Text item, and click on the drop-down arrow. This time you will find that a new object facultyBindingSource is created. As we discussed in Section 5.7, as soon as you finish one data binding, a new object of the data-binding source will be created and served for the form in which the binding source is located. Now we need to use this data-binding source to bind our OfficeLabel control. Expand this binding source until you find the Faculty table, then click the office column to finish this binding. An example of this expansion is shown in Figure 5.50.

- 3. In the similar way, you can finish the data binding for the rest of the three label controls: PhoneLabel, CollegeLabel, and EmailLabel. The binding relationship is PhoneLabel → phone column, CollegeLabel → college column, and EmailLabel → email column in the Faculty table.

Next, we need to use the DataSet Designer to build our data query with the SQL SELECT statement involved and modify the name of the FillBy() method for the facultyTableAdapter.

Open the Data Source window by clicking on the Data > Show Data Sources menu item from the menu bar. Right-click on any place inside that window and select Edit DataSet with the Designer item to open the DataSet Designer Wizard. Locate the Faculty table, then right-click on the last line of the Faculty table, and select the AddQuery item from the pop-up menu to open the TableAdapter Configuration Wizard.

On the opened Wizard, click on Next to keep the default command type. Use SQL statements and click on another Next to keep the default query type SELECT, which returns rows for the next dialog. Then click on the Query Builder button to open the Query Builder dialog.

![](img/11be9e4dde15044cb2e8250d8afd8922_311_0.png)

Figure 5.51 Example of the Query Builder.

In the middle graphical pane, move your cursor to the Filter column along the faculty_name line, then type a question mark and press the Enter key on your keyboard. In this way, we add a WHERE clause with a dynamic parameter that is represented by LIKE @Param1 in the SQL Server database. Note that the keyword LIKE is similar to an equals symbol used in the assignment operator in Microsoft Access query. In SQL Server data query, the LIKE is used instead of the equals symbol. Your finished Query Builder should match the one shown in Figure 5.51.

Click on the OK and the Next buttons to modify the name of the FillBy() method. Attach FacultyName to the end of the FillBy, so the modified name for this FillBy() method is FillByFacultyName(). Uncheck the Return a DataTable checkbox since we do not want to return any table. Click on the Next and then the Finish buttons to complete this configuration.

Now let's develop the code for querying the faculty information using this Faculty form with the Faculty data table in the database.

## 5.12 DEVELOP CODES TO QUERY DATA FROM FACULTY TABLE

In this section, we divide the coding job into two parts. Querying data from the Faculty table using the SQL Select method is discussed in part 1, and retrieving data using the LINQ method is provided in part 2. Furthermore, we only take care of the coding for the Select and the Back buttons' click methods, and the coding for all other buttons will be discussed and coded in the following sections.

### 5.12.1 Develop Codes to Query Data Using SQL SELECT Method

As we mentioned above, the pseudocode or the operation sequence of this data query can be described as follows:

- After the project runs, the user has completed the login process and selected the Faculty Information item from the Selection Form.
- The Faculty form will be displayed to allow users to select the desired faculty name from the Faculty Name ComboBox control.
- Then the user can click on the Select button to make a query to the Faculty data table to get all the information related to that desired faculty member.

The main coding job is performed within the Select button click method. But before we can do that coding, we need to add all faculty names into the Faculty Name ComboBox control. In this way, as the project runs, the user can select a desired faculty from that box. Since these faculty names should be displayed first as the project runs, we need to do this coding in the Faculty_Load method.

In the opened Solution Explorer window, choose the FacultyForm.cs and click on the View Code button to open the code window. On the opened window, scroll down to find the FacultyForm_Load method. Enter the codes shown in Figure 5.52 into this method.

Let's see how this piece of code works.

- A. First, we need to use the Add method to add all faculty names into the Faculty Name ComboBox control.

![](img/11be9e4dde15044cb2e8250d8afd8922_312_0.png)

Figure 5.52 Coding for the FacultyForm_Load method.

- B. Then we set the SelectedIndex value to 0, which means that the first faculty name that has an index value 0 has been selected as a default name as the project runs.

- C. This instruction is very important, and the purpose of this coding is to call the Select button's Click method to perform an SQL SELECT command, which is equivalent to clicking on the Select button by the user as the project runs. The reason we add this code is: The FillByFacultyName() method will not be called and the related faculty information cannot be reflected in five labels in the FacultyForm window when this Select button is clicked for the first time as the FacultyForm is loaded and opened without this instruction. In other words, in the first time the FacultyForm runs, you have to run this instruction to trigger the Select button to perform an SQL SELECT command to retrieve back the information and display it for the default selected faculty in this form.

- D. Two methods, TableAdapter and LINQ, are added into the ComboMethod ComboBox to allow users to select either one to perform the data query. Similarly, the first method, TableAdapter, is selected as the default method by setting up the SelectedIndex property of the ComboMethod to zero.

Another point to note is that we do not need to load and fill the Faculty table by using the default coding that is created and added by the system as this method is added into this project; therefore we have already deleted that code.

Now we need to do the coding for the Select Button Click method to perform the data query using the SQL SELECT method.

Click on the View Designer button to open the Faculty graphical user interface. On the opened Faculty form, double-click on the Select button to open this method, then enter the codes shown in Figure 5.53 into this method.

Let's see how this piece of code works.

- A. First, we need to clean up the Faculty table in the DataSet before it can be filled by setting the ClearBeforeFill property to True.

- B. Next, we need to call a user-defined method FindName(), which will be developed in Section 5.13, to identify and display the selected faculty image in the faculty PictureBox control.

![](img/11be9e4dde15044cb2e8250d8afd8922_313_0.png)

Figure 5.53 Coding for the Select button Click method.
