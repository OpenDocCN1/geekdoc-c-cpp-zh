![](bbox=[0.106, 0.103, 0.545, 0.447])

Figure 3.28 Choose Your Data Connection dialog box.

8. For the logon security, we prefer to use the default Windows Authentication mode. You can test this connection by clicking on the Test Connection button, and a successful connection message will be displayed if this connection is fine. Click on OK to go to the next step.

9. The Choose Your Data Connection dialog box appears again with all the settings we have created in the previous steps, which is shown in Figure 3.28.

10. Make sure that Save entity connection settings in App.Config is checked since we need this connection string when we access our database as the project runs. Also change this connection string to EDModelEntitiesConnString as shown in Figure 3.28. Click on the Next button to continue.

11. The Choose Your Database Objects dialog box appears, and this dialog box allows us to select the desired database objects such as tables, views, and stored procedures. Make sure to check both the Tables and the Stored Procedures checkboxes since we may need both of them. For the Views, which is optional and you can check it if you want to use this object to open and view the details for tables or stored procedures. But it will not hurt if you check it without using it later. So just check this object. Now expand the Tables and the Stored Procedures objects by clicking the small plus icon before each of them, and you can find all the data tables and stored procedures we developed for our sample database CSE_DEPT, which include five tables: LogIn, Faculty, Course, Student, and StudentCourse. Change the model name to CSE_DEPTModel. An example of this dialog box is shown in Figure 3.29.

12. Click on the Finish button to complete this process.

Now open the Solution Explorer window and you can find that an EDM named EDModel.edmx has been added into our project, which is shown in Figure 3.30. To see this EDM in Designer view, double-click on the new added Entity Data Model EDModel.edmx. The Designer view is shown in Figure 3.31.