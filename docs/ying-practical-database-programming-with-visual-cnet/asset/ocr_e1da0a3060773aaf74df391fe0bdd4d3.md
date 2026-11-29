R. The Fill() method of the DataAdapter is executed to retrieve all courses, including the new inserted courses, from the database and add them into the DataSet dsCourse.

S. A cleaning job is performed to release all objects used in this Web method.

T. Finally the DataSet that contains the updated course information is returned to the calling procedure.

Compared to the first Web method, it looks like more codes are involved in this method. Yes, it is true. However, this method has two functions: inserting data into the database and validating the inserted data from the database. In order to validate the data insertion for the first method, the second Web method must be executed. Therefore from the point of view of data insertion and data validation processes, the third Web method has less coding compared to the first one.

Now let's build and run our Web Service project to test this Web method using the built-in Web interface. Click on the Start Debugging button to run the project and click on our Web method SQLInsertDataSet from the built-in Web interface to start it. The parameters dialog box is displayed, which is shown in Figure 9.53. Enter the following parameters into each associated Value box as the data item of a new course:

![](bbox=[0.19, 0.45, 0.73, 0.92])

Figure 9.53 Finished parameter dialog box.