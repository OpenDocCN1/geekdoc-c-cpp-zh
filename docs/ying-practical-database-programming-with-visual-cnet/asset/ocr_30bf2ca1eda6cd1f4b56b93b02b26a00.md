each piece of course information to the associated member data defined in our base class, and an instance of this class will be returned as this method is done.

+   J. Otherwise, if this property returns false, which means that no row has been selected and returned from our database, a warning message is displayed and reported using the ReportError() method.

+   K. A cleaning job is performed to release all data objects used in this Web method.

+   L. Finally an instance of our base class SQLInsertBase, GetSQLResult that contains the queried course detailed information, is returned to the calling procedure.

The codes for the FillCourseDetail() method are shown in Figure 9.58. Let's take a closer look at this piece of code to see how it works.

+   A. Two arguments are passed into this method: The first one is our returned object, which contains all member data, and the second one is the DataReader, which contains queried course information. The point is that the passing mode for the first argument is passing by reference, which means that an address of our returned object is passed into this method. In this way, all modified member data that contain the course information in this returned object can be returned to the calling procedure or our Web method—GetSQLInsertCourse(). From this point of view, this method works just as a function, and our object can be returned as this method is completed.

+   B. The Read() method of the DataReader is executed to read course record from the DataReader.

+   C. Each column of queried course record is assigned to the associated member data in our base class Two system methods Convert.ToString() and Convert.ToInt32() are used to convert all data to the associated data types for this assignment.

Now let's build and run our project to test this Web method. Click on the BuildBuild Web Site menu item to build this project. Then click on the Start Debugging button to run the project. Select our Web method GetSQLInsertCourse from the built-in Web interface and enter CSE-665 as the course_id into the Value box, and then click on the Invoke button to run this Web method. The running result of this Web method is shown in Figure 9.59.

Six pieces of course information are displayed in XML tags except the course_id. We defined this member data as a string array CourseID[] with a dimension of 10. This member data is used for our second Web method—GetSQLInsert()—that returns an array that contains all course_id. Since we did not use it in this method, 10 elements on this CourseID[] array are set to true and displayed in this resulting file.

Click on the Close button located at the upper-right corner of this Web interface to terminate our service.

At this point, we have finished developing jobs in our Web Service project on the server side. In the following sections, we want to develop some professional Windows- and Web-based applications with beautiful graphic user interfaces to use the Web Service application we developed in this section. Those Windows-based and Web-based applications can be considered as Web Service clients.

A complete Web Service project WebServiceSQLInsert that contains all four Web methods can be found at the folder DBProjects/Chapter 9 located at the accompanying ftp site (see Chapter 1).