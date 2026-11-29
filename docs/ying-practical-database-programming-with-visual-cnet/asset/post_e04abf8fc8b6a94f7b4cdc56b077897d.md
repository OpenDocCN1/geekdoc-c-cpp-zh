
test our project. Also make sure that the start page is Login page by setting it up as the start page using the Start Options menu item.

Click on the Start Debugging button to run the project. Enter the suitable username and password such as jhenry and test to the Login page, and select the Faculty Information item from the Selection page to open the Faculty page. Click on the Insert button to open the Insert page and enter the following data as the information for inserting a new faculty member:

- Mhamed.jpg Faculty Photo textbox
- M56789 Faculty ID textbox
- Ali Mhamed Faculty Name textbox
- Professor Title textbox
- MTC-353 Office textbox
- 750-378-3355 Phone textbox
- University of Main College textbox
- amhamed@college.edu Email textbox

Your finished new faculty information page should match the one shown in Figure 8.37.

Click on the Insert button to insert this new record into the database. The Insert button is immediately disabled and the associated faculty image is displayed in the PhotoBox, which is shown in Figure 8.37.

Click on the Back button to return to the Faculty page, and next we need to perform data validation to confirm our data insertion is successful.

![](img/11be9e4dde15044cb2e8250d8afd8922_694_0.png)

## 8.4.6 Validate Data Insertion

To validate the new inserted data from the Faculty page, we need to do some modifications to the coding in the Faculty page and add some codes to this page to allow us to retrieve the new inserted record from the database and display it on this page. The following methods need to be modified:

- Page_Load() method
- ShowFaculty() method

Let's first take care of the first method, Page_Load() method. After a new faculty record is inserted into the database from the Insert page and returned to the Faculty page, the new inserted faculty name should be added into the combobox control ComboName to allow the user to select it to retrieve the new inserted information for the selected faculty. To do this, we need to add the codes shown in Figure 8.38 into the Page_Load() method of the Faculty page.

The codes we developed in the previous section have been highlighted with shading. The function of this piece of new added code is: Each time, when the server posts a refreshed Faculty page to the client, we need to inspect whether a new faculty record has been inserted into the database by checking the global variable FacultyName, which is stored in the Application state. If this global variable is empty, which means that no data insertion occurred, we need to do nothing. However, if this variable contains a valid faculty name, which means that a data insertion has occurred, we need to add this new inserted faculty name into the combobox control ComboName to allow users to select this new faculty from the control to perform the associated data actions against the database. After this new faculty name is added into the combobox control, we need to reset this global variable to avoid the multiple additions of the same faculty name into the ComboName control.

```
protected void Page_Load(object sender, EventArgs e)
{
    if ((!IsPostBack))
    {
        ((SqlConnection)Application["sqlConnection"]).State = ConnectionState.Open;
        ((SqlConnection)Application["sqlConnection"]).Open();
    }
    if (!IsPostBack)
    {
        ComboName.Items.Add("String.Empty");
        ComboName.Items.Add("Sultan Brar");
        ComboName.Items.Add("Black Anderson");
        ComboName.Items.Add("Steve Johnson");
        ComboName.Items.Add("Jenny King");
        ComboName.Items.Add("David Brown");
        ComboName.Items.Add("Debby Angles");
        ComboName.Items.Add("Jeff Young");
    }
    if ((string)Application["FacultyName"] != string.Empty)
    {
        ComboName.Items.Add((string)Application["FacultyName"]);
        Application["FacultyName"] = string.Empty;
    }
}
```

Figure 8.38 Modified coding for the Page_Load method.

During the data insertion process, the user may want to insert a faculty photo by entering the name of the faculty photo file into the Faculty Photo textbox. However, another possibility is that the user may not want to insert any faculty photo with that data insertion. In that case, the content of the Faculty Photo textbox should be empty. Recall that when we developed the coding for the Insert button's Click method in the Insert page (refer to Section 8.4.4), we used a global variable FacultyImage that is stored in the Application state to store the name of the new inserted faculty photo file. Now when we validate that data insertion, we need to confirm whether the user inserted a faculty photo or not by checking that global variable FacultyImage.

Open the user-defined ShowFaculty() method and add the codes shown in Figure 8.39 into this method. The modified codes have been highlighted in bold. The function of these new added codes is that a default faculty photo file Default.jpg will be assigned to the FacultyImage variable if the global variable FacultyImage is empty, which means that the user does not want to add a new faculty photo with that data insertion and the Faculty Photo textbox in the Insert page is blank. Otherwise the faculty photo file stored in the Application state will be assigned to the FacultyImage variable that will be displayed later in the PhotoBox image control in the Faculty page.

![](img/11be9e4dde15044cb2e8250d8afd8922_696_0.png)

Figure 8.39 Modifications to the coding of ShowFaculty method.

Compared with the original coding we did for this part, it can be found that the warning message box, which will be displayed if no matched faculty image can be found from this ShowFaculty method, has been removed. Right now the default faculty image will be displayed. Either the global variable FacultyImage is empty or no matched faculty image can be found. The reason we made this modification to this part is that we want our project more professional and neat. Of course, if you like to keep that warning message box to indicate the situation in which no matched faculty image can be found, you can add another global variable to monitor whether the Insert page has been executed or not. If the Insert page has not been executed and no matched faculty image can be found, the warning message should be displayed. Otherwise, the default faculty image should be displayed.

Now we have completed all modifications to the coding on our Faculty page, and we can now run the project to test our data insertion function via the website. Recall that we have already inserted a new faculty record with the faculty name Ali Mhamed into the Faculty table in the last section. In order to validate this insertion, we need to run the project and insert this new record again. To avoid the duplicated insertion, we need first to open our sample database to delete that new inserted record from the Faculty table. Open SQL Server 2005 SQL Server Management Studio Express, and then open our sample database CSE_DEPT.mdf that is located at the folder C:\Database\SQLServer and the Faculty table, and delete that new inserted record.

Click on the Start Debugging button to run our project. Enter the suitable username and password to the Login page, and select the Faculty Information item from the Selection page to open the Faculty page. Click on the Insert button to open the Insert page and enter the following data as the information for a new faculty member:

- Mhamed.jpg Faculty Photo textbox
- M56789 Faculty ID textbox
- Ali Mhamed Faculty Name textbox
- Professor Title textbox
- MTC-353 Office textbox
- 750-378-3355 Phone textbox
- University of Main College textbox
- amhamed@college.edu Email textbox

Click on the Insert button to insert this new record into the database. Then click on the Back button to return to the Faculty page to perform the data validation.

Go to the ComboName combobox control, and you can find that the new inserted faculty name Ali Mhamed is already there. Click on it to select this faculty and then click on the Select button to retrieve this new inserted record from the database and display it in this page. The inserted record is displayed in this page, which is shown in Figure 8.40.
