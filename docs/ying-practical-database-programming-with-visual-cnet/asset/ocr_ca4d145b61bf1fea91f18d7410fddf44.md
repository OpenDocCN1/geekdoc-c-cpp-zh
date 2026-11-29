![](bbox=[0.106, 0.102, 0.592, 0.353])

Figure 7.19 Confirmation of the data updating operation.

Click on the Update button to update this record in the Faculty table in the database.

To confirm this data updating, click on the drop-down arrow on the combobox control ComboName. First, we can select any other faculty from the list and click on the Select button to show the information for that faculty. Then select the updated faculty (Peter Bai) from the combobox control ComboName and click on the Select button to try to retrieve this updated faculty information and display it in this form. Immediately you can find that the selected faculty information has been updated and displayed, which is shown in Figure 7.19. Our data updating is successful.

Now let's test our data deleting function. Keep the updated faculty name unchanged in the combobox control ComboName and click on the Delete button to try to delete it from the Faculty table in the database. Click on Yes to the confirmation message box, and then you can find that all information related to the deleted faculty is removed from all textboxes. To confirm that data deleting, click on the Select button to try to retrieve the deleted record from the Faculty table. A message “No matched faculty found” is displayed to indicate that the selected faculty and the related information have been deleted from the database. Yes, our data deleting is also successful.

Before we can finish this section, it is highly recommended to recover the deleted faculty information involved in the Faculty, Login, Course, and the StudentCourse tables in our sample Oracle database CSE_DEPT. Open the sample Oracle database and refer to Section 7.6.2.2 in Chapter to complete these data recoveries.

A complete project OracleUpdateDeleteRTObject can be found from the folder DBProjects(Chapter 7 located in the accompanying ftp site (see Chapter 1).

# 7.8 UPDATE AND DELETE DATA IN DATABASE USING STORED PROCEDURES

As we mentioned in the previous sections, performing the data updating among related tables is a very challenging topic. But the good news is that most of the time it is uncece-