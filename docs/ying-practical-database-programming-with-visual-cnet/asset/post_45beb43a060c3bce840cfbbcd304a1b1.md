
## 6.2.8 Develop Codes to Insert Data Using TableAdapter.Insert Method

Open the graphical user interface of the Insert Faculty Form by clicking the View Designer button from the Solution Explorer window, and then double-click the Insert button to open its Click method and add the codes that are shown in Figure 6.11 into this method.

Recall that we have created some codes for this method in Section 6.2.5.2 to perform the data validation. Thus, these codes are indicated by shading in the background.

Let’s have a look at this piece of code to see how it works.

- A. A local integer variable intInsert is declared here, and it is used to hold the returned value from execution of the TableAdapter.Insert() method. The value of this returned integer, which indicates how many records have been successfully inserted or affected to the database, can be used to determine whether this data insertion is successful or not. A returned value of zero means that no record is added or affected to the database; in other words, this insertion has failed.

- B. If the user selected the TableAdapter Insert method to perform this data insertion, the query function InsertFaculty(), which we built in the last section by using the TableAdapter Query Configuration Wizard, will be called to complete this data insertion. Seven pieces of new information, which is about the new inserted faculty and entered by the user into seven textboxes, will be inserted to the Faculty table in the database.

```
private void cmdInsert_Click(object sender, EventArgs e)
{
    int chk = 0; intInsert = 0;
    CreateFacultyCollection();
    chk = CheckFacultyCollection();
    if (chk == 0)
    {
        MessageBox.Show("OK, No problem and no TextBox is empty...");
        if ((chkPhoto.Checked == true && (txtPhotoName.Text == "" || txtPhotoLocation.Text == ""))
            || (chkPhoto.Checked == false && txtPhotoName.Text == ""))
        {
            comboMethod.Text = "TableAdapter Insert";
            intInsert = facultyTableAdapter.InsertFaculty(txtID.Text, txtName.Text, txtOffice.Text,
                txtPhone.Text, txtCollege.Text, txtTitle.Text, txtEmail.Text);
        }
        else
        {
            // coding for the second method TableAdapter Update().....
        }
        if (intInsert != 0) // data insertion is successful
        {
            cmdCancel.PerformClick(); // clear up all faculty information
            cmdInsert.Enabled = false; // disable the Insert button to avoid the duplicated insertion
        }
        else
        {
            MessageBox.Show("The data insertion is failed");
            cmdInsert.Enabled = true; // enable the Insert button to allow the insertion
        }
    }
    RemoveFacultyCollection(); // remove all textboxes from the collection
}
```

Figure 6.11 Modified coding for the Insert button Click method.

- C. If the user selected the TableAdapter.Update() method to perform this data insertion, the data insertion should be performed by calling that method. The coding for this method will be discussed in the next section.

- D. If this data insertion is successful, the returned integer value will reflect the number of records that have been inserted into the database correctly. As we mentioned in step A, a returned value of nonzero indicates that this insertion is successful. An equivalent clicking on the Cancel button is executed to trigger that button’s Click method to clean up all inserted faculty information from the six textboxes to make them ready for the next data insertion.

- E. If the intInsert returns a zero, this data insertion has failed. A MessageBox will be displayed with a warning message to indicate this situation to the user. One point we need to emphasize is that when performing a data insertion, the same data can only be inserted into the database once, and the database does not allow multiple insertions of the same data item. To avoid multiple insertions, in this application (actually in most popular applications) we need to disable the Insert button once a record is inserted successfully (refer to step D). If the insertion has failed, we need to recover or reenable the Insert button to allow the user to try another insertion later.

![](img/11be9e4dde15044cb2e8250d8afd8922_483_0.png)

Most databases, including Microsoft Access, SQL Server, and Oracle, do not allow multiple data insertions of the same data item into the databases. Each data item or record can only be added or inserted into the database once. In other words, no duplicating record can be added or exists in the database. Each record in the database must be unique. The popular way to avoid this situation is to disable the Insert button after one insertion is done.

From the above explanations, we know that it is a good way to avoid the multiple insertions of the same data item into the database by disabling the Insert button after that insertion is successfully completed. A question arises: When and how can this button be enabled again to allow us to insert some other different new records if we want to do that later? The answer to this question is to develop another method to handle this issue. Think about it. When we want to insert new different data items into the database, first we must enter each piece of new faculty information into each associated textbox such as txtID, txtName, txtOffice, txtPhone, txtTitle, txtCollege, and txtEmail. In other words, as long as the content of a textbox is changed, which means that a new different record has been inserted, we should enable the Insert button at that moment to allow users to perform this new insertion. Visual C#.NET did provide an event called TextChanged and an associated method for the textbox control. Therefore, we can use this event and method to enable the Insert button as long as a TextChanged event occurs. Well, another question arises: With which textbox’s TextChanged event should we trigger the associated method to enable the Insert button to allow users to insert a new record? Can any textbox’s TextChanged event do this? To answer this question, we need to review the data issue in the database. As you know, in our sampling database CSE_DEPT (actually in our Faculty data table), it identifies a record based on its primary key. In other words, only those records with different primary keys can be considered as different records. So the solution to our question is: If the content of the textbox that stores the primary key, in our case it is the txtID that stores the faculty_id, is changed, it means that a new record will be inserted. As this happens, that textbox’s TextChanged method should be triggered to enable the Insert button.

![](img/11be9e4dde15044cb2e8250d8afd8922_484_0.png)

Figure 6.12 Coding for the TextChanged method.

To open the TextChanged method for the textbox txtID, open the graphical user interface of the Insert Faculty form window by clicking on the View Designer button from the Solution Explorer window, and then double-click on the txtID (Faculty ID) textbox to open its TextChanged method. Enter the codes into this method shown in Figure 6.12.

The coding for this method is simple: Enable the Insert button by setting the Enabled property of that button to true as the txtID TextChanged event occurs.

Now that we have finished the coding for the first data insertion method, let's continue to do the coding for the second method, TableAdapter.Update method.

## 6.2.9 Develop Codes to Insert Data Using TableAdapter.Update Method

When a data-driven application uses DataSet to store data, as we did for this application by using the CSE_DEPTDataSet, one can use the TableAdapter.Update() method to insert or add a new record into the database.

To insert a new record into the database using this method, two steps are needed:

- 1. Add new records to the desired data table in the DataSet; for example, in this application, the Faculty table in the DataSet CSE_DEPTDataSet.

- 2. Call the TableAdapter.Update() method to update new added records from the data table in the DataSet to the data table in the database. The amount of data to be updated can be controlled by passing the different argument in the Update() method, either an entire DataSet, a DataTable, an array of DataRow, or a single DataRow.

Now let's develop our codes based on these two steps to insert data using this method. Reopen the graphical user interface of the Insert Faculty form window and double-click on the Insert button to open its Click method. We have already developed most codes for this method in the last section, and now we need to add the codes to perform the second data insertion method. Browse to the else block (step E in Figure 6.11), and enter the codes shown in Figure 6.13 into this block.

In order to distinguish between the new codes and the old codes that have been added before, all old codes are indicated with shading.

Let's take a close look at this piece of new inserted code to see how it works.

- A. First, we need to declare a new object of the DataRow class. Each DataRow object can be mapped to a real row in a data table. Since we are using the DataSet to manage all data tables in this project, the DataSet must be prefixed before the DataRow object. Also we need to create a row in the Faculty data table, the FacultyRow is selected as the DataRow class.
