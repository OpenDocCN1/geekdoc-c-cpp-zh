Click on the Faculty table from the table list, and then click on the Data tab to open the Faculty table. It can be found that the faculty member Peter Bai with a faculty_id = 878880 has been deleted from this Faculty table. The creation and execution of our data storing procedure DeleteFaculty_SP are successful!

It is highly recommend to recover all deleted records related to this faculty member deletion using the Insert Row button. Refer to Section 7.6.2.2 to complete this data recovery. The order used to recover the deleted records is important. The correct order is: You must first recover the deleted faculty member from the Faculty table since it is a parent table, and then you can recover all other deleted records for all other related child tables, such as the Course, the Login, and the StudentCourse tables.

Now Close the Oracle Database 10g XE after these stored procedures have been created and tested successfully. Next we need to call these stored procedures from the Visual C#.NET project to perform the data updating and deleting functions.

# 7.8.3.3 Call Stored Procedures to Perform Data Updating and Deleting

Since we have finished the modifications to our new project in Section 7.8.3.1, now let’s run our project to test the data updating and deleting functions by calling the stored procedures we developed in the last section.

Click on the Start Debugging button to run our project, enter the suitable username and password to the Login Form, and then select the Faculty Information item from the Selection form to open the Faculty Form window. Select the faculty member Ying Bai from the combobox control, and click on the Select button to display the information for the selected faculty.

To update this faculty member, enter the following information into the associated textboxes to perform this data updating:

| Tailor Bai | Name textbox |
| Distinguished Professor | Title textbox |
| MTC-228 | Office textbox |
| 750-378-1222 | Phone textbox |
| University of Miami | College textbox |
| tbai@college.edu | Email textbox |

Click on the Update button to call the stored procedure to update this faculty information in the Faculty table in our sample database.

To confirm this updating, click on the drop-down arrow of the combobox control ComboName and select our new updated faculty member Tailor Bai from the box. Click on the Select button to retrieve that updated faculty information from the database and display it in this form. Click on OK to the MessageBox since we did not include any updated faculty photo for this faculty updating. Immediately you can find that the updated faculty information is returned and displayed, which is shown in Figure 7.43.

Next let’s test the data deleting action by clicking on the Delete button to try to delete this updated record. Click on Yes to the MessageBox to perform this deleting. Immediately all information in textboxes is removed. To confirm this data deleting, click on the Select button to try to retrieve the deleted faculty information. A warning message “No matched faculty found” is displayed, which means that the selected faculty member has