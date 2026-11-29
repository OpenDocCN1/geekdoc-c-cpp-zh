Click on OK to close this dialog and set up the cascaded relationship for Delete Rule and the Update Rule items, and then click on the Close button to close the Foreign Key Relationships dialog box. Go to the File|Save StudentCourse menu item and click on Yes for the following dialog box to save this relationship.

Now right-click on the Keys folder under the dbo.StudentCourse table, and select the Refresh item. Immediately you can find our new created relationship key FK_StudentCourse_Student.

# ## 2.10.4.5 Create Relationship Between Course and StudentCourse Tables

The relationship between the Course and the StudentCourse tables is one-to-many, and the course_id in the Course table is a primary key and the course_id in the StudentCourse table is a foreign key.

Right-click on the Keys folder under the dbo.StudentCourse table from the Object Explorer window and select the New Foreign Key item from the pop-up menu. On the opened Foreign Key Relationships dialog, change the name of this new relationship to FK_StudentCourse_Course in the (Name) box and press the Enter key on the keyboard.

In the opened Tables and Columns dialog box, select the Course table from the Primary key table combobox and select the course_id from the box that is just under the Primary key table combobox. Then select the course_id from the box that is just under the Foreign key table combobox. Your finished Tables and Columns dialog should match the one shown in Figure 2.39.

Click on OK to close this dialog and do not forget to establish a cascaded relationship for the Delete Rule and the Update Rule items, and then click on the Close button to close the Foreign Key Relationships dialog box. Then go to the File|Save StudentCourse menu item and click on Yes for the following dialog box to save this relationship.

![](bbox=[0.19, 0.64, 0.68, 0.91])

Figure 2.39 Finished Tables and Columns dialog.