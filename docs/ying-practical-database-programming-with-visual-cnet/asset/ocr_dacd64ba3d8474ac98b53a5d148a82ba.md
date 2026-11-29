by the user, our client project should be terminated. Open this method and replace the original codes with the following codes to this method to close our client project:

```
Response.Write("<script>window.close()</script>");
```

In this way, our client page will be terminated when the script command close() is executed.

At this point, we have finished all the coding operations for this Web-based client project. Before we can run this project to test the data insertion and validation functions, make sure that the following operations have been performed:

+   Our main Web page Course.aspx has been set as the starting page. This can be done by right-clicking on our main Web page and selecting the item Set As Start Page from the pop-up menu.

+   Our Web Service WebServiceSQLInsert is in the open status, and this can be checked by locating a small white icon on the status bar at the bottom of the screen. If you cannot find this icon, open our Web Service project and click on the Start Debugging button to run it. After the Web Service starts to run, you can close it if you like, but it is still in the open status.

+   Two new course records, CSE-535 and CSE-526, which we inserted before by testing the Insert Button's click method, should have been deleted from our sample database since we want to insert the same course records in this test.

Now click on the Start Debugging button to run our client project. First, let's test the data insertion function. Select the Stored Procedure method from the Method combobox control, select the default faculty Ying Bai from the Faculty Name combo box control, and enter the first new course information as shown in Table 9.2 into the associated textboxes, and then click on the Insert button. Perform the similar operation to insert the second new course information as shown in Table 9.3 with the DataSet method selected. Your running Web page should match the one shown in Figure 9.69.

| Controls | Input Parameters |
| :--- | :--- |
| Method: | Stored Procedure Method |
| Faculty Name: | Ying Bai |
| Course ID: | CSE-535 |
| Course Name: | Dynamic Modeling Systems |
| Schedule: | T-H: 11:00-12:25 PM |
| Classroom: | TC-325 |
| Credits: | 3 |
| Enrollment: | 25 |

| Controls | Input Parameters |
| :--- | :--- |
| Method: | DataSet Method |
| Faculty Name: | Ying Bai |
| Course ID: | CSE-526 |
| Course Name: | Embedded Microcontrollers |
| Schedule: | M-W-F: 9:00-9:55 AM |
| Classroom: | TC-308 |
| Credits: | 3 |
| Enrollment: | 32 |