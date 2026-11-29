# 9.7.3.5 Modify Codes in SelectedIndexChanged Method

Open the SelectedIndexChanged method of the listbox control CourseList and perform the modifications shown in Figure 9.100 to this method. Let's take a closer look at these modifications.

+   A. Rename the new instance's name to wsSQLSelect and change the Web proxy class's name to WS_SQLUpdateDelete.WebServiceSQLUpdateDelete.
+   B. Change the instance name of our Web proxy class from wsSQLInsert to wsSQLSelect and Web method's name from GetSQLInsert to GetSQLCourseDetail.
+   C. Change the name of the member data from SQLInsertOK to SQL0K.
+   D. Change the name of the member data from SQLInsertError to SQLError.

The modification to the related user-defined method FillCourseDetail() is to change the data type of the passed argument from WS_SQLInsert.SQLInsertBase to WS_SQLUpdateDelete.SQLBase.

At this point, we have finished all modifications to this Web-based client project, and now it is time for us to run this project to access our Web Service to perform the data updating and deleting actions. However, before we can run this project, make sure that our Web Service project WebServiceSQLUpdateDelete is in the open status. This can be identified by a small white icon located in the status bar at the bottom of the screen. If you cannot find such icon, open our Web Service project WebServiceSQLUpdateDelete and click on the Start Debugging button to run it. As long as our Web Service runs once, it can be closed by clicking on the Close button to terminate it, but the small white icon should be in there, which means that our Web Service is open and ready to be accessed.

Now click on the Build|Build Web Site menu item to build our project. You may encounter some compiling errors: One is the txtCourseId_TextChanged definition and the other one is the cmdInsert_Click definition. Both errors are located at the Course.aspx page since we have deleted those two methods. Open that page and remove those definitions from the Course.aspx page. Rebuild project and click on the Start Debugging button from our client project to run it. First, let's test the data updating function by

![](bbox=[0.123, 0.693, 0.814, 0.918])

Figure 9.100 Modified codes for the SelectedIndexChanged method.