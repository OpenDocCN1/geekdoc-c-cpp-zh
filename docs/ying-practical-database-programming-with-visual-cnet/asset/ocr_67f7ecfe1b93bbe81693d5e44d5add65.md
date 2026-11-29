Let's take a quick review of this piece of code to see how it works.

+   A. A string variable errMsg is created, and this variable is used to store the possible error message to be displayed via a Java alert() method if any error occurs during the data insertion action processing.
+   
+   B. If the user selected the Stored Procedure method to perform this data insertion, the Web method SetsQLInsertSP(), which is developed in the Web Service, is executed to call the associated stored procedure to insert a new course record into our sample database. Any error encountered during the execution of this Web method will be displayed and reported.
+   
+   C. If the user chose the DataSet method to perform this data insertion, we need to set a flag to tell the project that a DataSet data insertion has been performed.
+   
+   D. This flag is stored into a global variable using the Application state function. The reason we need to make this step is that the Web method SQLInsertDataSet() has two functions: insert data into the database and retrieve data from the database. However, in order to perform data retrieval using this method, first we must insert data using this method. Otherwise no data can be retrieved if no data insertion is performed using this DataSet method. The reason we use an Application state to store this flag is that our Web Client project will run on a Web server, and the server will send back a refreshed page to the client each time a request is sent to the server. Therefore all global variable values will also be refreshed when a refreshed page is sent back. However, the Application state is never changed, no matter how many times our client page is refreshed.
+   
+   E. The associated Web method SQLInsertDataSet() is called to insert this new course record into the database. Similarly, if any error is encountered during this calling process, it will be displayed and reported immediately.
+   
+   F. The returned DataSet object wsDataSet that contains all course_ids is a field-level variable. Because of the same reason we discussed in step D, we need to use an Application state to store this DataSet since we need to pick up all course_ids from it when we perform the validation process later after clicking the Select button. Otherwise the content of this DataSet will be refreshed each time when a refreshed Course page is sent back.
+   
+   G. Finally the Insert button is disabled to avoid multiple insertion of the same data into the database.

# 9.4.5.3.3 Develop Codes for TextChanged Method of CourseID Textbox

The codes for this event method are very simple. Open this method by double-clicking on the Course ID textbox from the Web page window and enter the following code into this method:

```
cmdInsert.Enabled = true;
```

As we mentioned, after a new course record has been inserted into the database, the Insert button must be disabled to avoid the possible multiple insertion of the same record into the database. However, as the next new course record is ready to be inserted into the database, this Insert button should be enabled to allow users to do that insertion. To distinguish between the existing and a new course record, the content of the Course ID textbox or the course_id column is a good candidate since it is a primary key in our Course data table. Each course_id is a unique identifier for each course record, and therefore as long as the content of this Course ID textbox changed, which means that a new course record is ready to be inserted, the Insert button should be enabled for this situation.