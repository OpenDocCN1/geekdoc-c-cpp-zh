+   - P99875 Faculty ID textbox
+   - Peter Jones Faculty Name textbox
+   - Professor Title textbox
+   - MTC-225 Office textbox
+   - 750-330-5587 Phone textbox
+   - University of Chicago College textbox
+   - pjones@college.edu Email textbox

Keep the Faculty Photo checkbox unchecked, and your finished information should match Figure 6.52.

Click on the Insert button to insert this new record into the Faculty data table in the database. Immediately all textboxes, except the Faculty ID, become empty and the Insert button is disabled. Click on the Back button to return to the Faculty Form window, and then click on the Back and Exit buttons for the Faculty and the Selection forms to terminate the project. Our data insertion is successful!

Wait a moment. How do you know this data insertion is successful? We should find a way to confirm this. Well, an easy way is that the new inserted data should be able to be read back from the database and can be displayed if this insertion is successful. We have a very good candidate form to perform this data validation, the Faculty Form, because we already developed the codes for this form to perform the data query. Now let's add some codes to this Faculty Form to perform our data validation job for this new inserted data.

# 6.6.5 Validate Data After Data Insertion

To validate the new inserted faculty record, the Faculty Form window is used. The function of this validation is to read back the new inserted faculty record from the database and display it on the Faculty Form to confirm that the data insertion is successful. We need to use the codes we developed for the Select button's Click method in Chapter 5 to perform this data query.

To use the Select button and its Click method in the Faculty Form window to confirm our data insertion, we need to perform the following modifications to both the Insert Faculty Form and the Faculty Form code windows. First, let's do the coding modifications for the Faculty Form code window:

+   1. Modify the codes inside the constructor of the Faculty Form to retrieve the current faculty members from the Faculty table in the database. This can be realized by adding a new user-defined method UpdateFaculty().
+   
+   2. Modify the codes inside the Insert button's Click method by adding an instruction to set up an instance of the FacultyForm class in the InsertFacultyForm window. The reason for that is because we need to use some object and method located in the FacultyForm window from the InsertFacultyForm, such as the ComboName and the UpdateFaculty(), to update the faculty members stored in the ComboName box in the FacultyForm window. By setting up this instance, we can easily call and use the FacultyForm from the InsertFacultyForm object.