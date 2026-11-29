
During the process of creating relationships between tables, sometimes an error message may be displayed to indicate that some tables are used by other users and are not locked to allow you to perform this relationship creation. In that case, just save your current result, close your database, and exit Access. This error will be solved when you restart Access and open your database again. The reason for that is because some tables are considered to be used by you when you finished creating those tables and continue to perform the creating of the relationships between them.

![](img/11be9e4dde15044cb2e8250d8afd8922_73_0.png)

Figure 2.21 Completed relationships for tables.

## 2.10 CREATE MICROSOFT SQL SERVER 2005 SAMPLE DATABASE

After you finished the installation of SQL Server Management Studio Express (refer to Appendix B), you can begin to use it to connect to the server and build your database. To start, go to **Start|All Programs|Microsoft SQL Server 2005** and select **SQL Server Management Studio Express**. A connection dialog is opened as shown in Figure 2.22. Your computer name followed by your server name should be displayed in the Server name: box. In this case, it is YBAI\SQLXPRESS55. The Windows NT default security engine is used by selecting the **Windows Authentication** method from the Authentication box. The User name box contains the name you entered when you registered your computer. Click on the **Connect** button to connect your client to your server.

![](img/11be9e4dde15044cb2e8250d8afd8922_74_0.png)

Figure 2.22 Connect to the SQL Server 2005.

![](img/11be9e4dde15044cb2e8250d8afd8922_74_1.png)

Figure 2.23 Opened server management studio.

The Server Management Studio is opened when this connection is completed, which is shown in Figure 2.23.

To create a new database, right-click on the Databases folder from the Object Explorer window, and select the New Database item from the pop-up menu. Enter CSE_DEPT into the Database name box in the New Database dialog as the name of our database, keep all other settings unchanged and then click on the OK button. You can

![](img/11be9e4dde15044cb2e8250d8afd8922_75_0.png)

Figure 2.24 New table window.

find that a new database named CSE_DEPT is created, and it is located under the Database folder in the Object Explorer window.

Then you need to create data tables. For this sample database, you need to create five data tables: Login, Faculty, Course, Student, and StudentCourse. Expand the CSE_DEPT database folder by clicking on the plus symbol next to it. Right-click on the Tables folder and select the New Table item, a new table window is displayed, which is shown in Figure 2.24.

### 2.10.1 Create Login Table

A default data table named dbo.Table_1 is created as shown in Figure 2.24. Three columns are displayed in this new table: Column Name, Data Type, and Allow Nulls, which allow you to enter the name, the data type, and checkmark for each column. You can check the checkbox if you allow that column to be empty, otherwise do not check it if you want that column to contain a valid data. Generally for the column that has been selected to work as the primary key, you should not check the checkbox associated with that column.

The first table is Login table, which has four columns with the following column names: user_name, pass_word, faculty_id, and student_id. Enter those four names into the four Column Names columns. The data types for these four columns are all nvarchar(50), which means that this is a varied character type with a maximum letters of 50. Enter those data types into each Data Type column. The first column user_name is selected as the primary key, so leave the checkbox blank for that column and check the other three checkboxes.

To make the first column user_name as a primary key, click on the first row and then go to the Toolbar and select the primary key (displayed as a key) tool. In this way, a symbol of the primary key is displayed on the left of this row, which is shown in Figure 2.24.

Before we can continue to finish this LogIn table, we need first to save and name this table. Go to File|Save Table_1 and enter the LogIn as the name for this new table. Click on the OK button to finish this saving. A new table named dbo.LogIn is added into the new database under the Tables folder in the Object Explorer window.

To add data into this LogIn table, right-click on this table and select Open Table item from the pop-up menu. Enter all login data that is shown in Table 2.18 into this table. Your finished LogIn table should match the one shown in Figure 2.25.

Table 2.18 Data in the LogIn Table

| user_name | pass_word | faculty_id | student_id |
|---|---|---|---|
| abrown | america | B66750 | NULL |
| ajade | tryagain | NULL | A97850 |
| awoods | smart | NULL | A78835 |
| banderson | birthday | AS2990 | NULL |
| bvalley | see | NULL | B92996 |
| dangles | tomorrow | A77587 | NULL |
| hsmith | try | NULL | H10210 |
| jerica | excellent | NULL | J77896 |
| jherry | test | H99118 | NULL |
| jking | goodman | K69880 | NULL |
| shballa | india | B86590 | NULL |
| sjohnson | jeremy | J33486 | NULL |
| ybal | reback | B78880 | NULL |

![](img/11be9e4dde15044cb2e8250d8afd8922_76_0.png)

Figure 2.25 Finished LogIn table.

One point to note is that you must place a NULL for any field that has no value in this Login table since it is different for the blank field between the Microsoft Access and the SQL Server database. Go to the File|Save All item to save this table. Now let's continue to create the second table Faculty.

### 2.10.2 Create Faculty Table

Right-click on the Tables folder under the CSE_DEPT database folder and select the New Table item to open the design view of a new table, which is shown in Figure 2.26.

For this table, we have seven columns: faculty_id, faculty_name, office, phone, college, title, and email. The data type of the faculty_id is nvarchar(50), and all other data types are text since all of them are string variables. The reason we selected the nvarchar(50) as the data type for the faculty_id is that a primary key can work for this data type but it does not work for the text. The finished design view of the Faculty table should match the one shown in Figure 2.26.

Since we selected the faculty_id column as the primary key, click on that row and then go to the Toolbar and select the primary key tool. In this way, the faculty_id is chosen as the primary key for this table, which is shown in Figure 2.26.

Now go to the File menu item and select the Save Table_1 and enter Faculty into the box for the Choose Name dialog as the name for this table; click on OK to save this table.

Next you need to enter the data into this Faculty table. To do that, first open the table by right-clicking on the dbo.Faculty folder under the CSE_DEPT database folder in the Object Explorer window, and then select Open Table item to open this table. Enter the data shown in Table 2.19 into this Faculty table. Your finished Faculty table should match the one shown in Figure 2.27.

![](img/11be9e4dde15044cb2e8250d8afd8922_77_0.png)

Figure 2.26 Design view of the Faculty table.

Table 2.19 Data in the Faculty Table

| faculty_id | faculty_name | office | phone | college | title | email |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A52990 | Black Anderson | MTC-218 | 750-378-9987 | Virginia Tech | Professor | banderson@college.edu |
| A77587 | Debby Angles | MTC-320 | 750-330-2276 | University of Chicago | Associate Professor | dangles@college.edu |
| B66750 | Alice Brown | MTC-257 | 750-330-6650 | University of Florida | Assistant Professor | abrown@college.edu |
| B78880 | Ying Bai | MTC-211 | 750-378-1149 | Florida Atlantic University | Associate Professor | ybai@college.edu |
| B86590 | Satsai Bhatia | MTC-214 | 750-378-1061 | University of Notre Dame | Associate Professor | sbhatia@college.edu |
| H99118 | Jeff Henry | MTC-336 | 750-330-8650 | Ohio State University | Associate Professor | jhenry@college.edu |
| J33486 | Steve Johnson | MTC-118 | 750-330-1116 | Harvard University | Distinguished Professor | sjohnson@college.edu |
| K69880 | Jenny King | MTC-324 | 750-378-1230 | East Florida University | Professor | jking@college.edu |

![](img/11be9e4dde15044cb2e8250d8afd8922_78_0.png)

Figure 2.27 Completed Faculty Table.

Now go to the File menu item and select Save All to save this completed Faculty data table. Your finished Faculty data table will be displayed as a table named dbo.Faculty, which has been added to the new database CSE_DEPT under the folder Tables in the Object Explorer window.

### 2.10.3 Create Other Tables

In a similar way, you need to create three more tables: Course, Student, and StudentCourse. Select course_id, student_id, and s_course_id as the Primary keys for these three tables (refer to Tables 2.20, 2.21, and 2.22). For the data type selections, follow the directions below:

The data type selections for the Course table:

- course_id—nvarchar(50) (primary key)
- credit—float
- enrollment—int
- faculty_id—nvarchar(50)
- all other columns—either nvarchar(50) or text
