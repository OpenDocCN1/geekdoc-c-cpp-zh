Table 8.7 Data to Be Added into the Faculty Table

| faculty_id | faculty_name | office | phone | college | title | email |
|---|---|---|---|---|---|---|
| B78880 | Ying Bai | MTC-211 | 750-378-1148 | Florida Atlantic University | Associate Professor | ybai@college.edu |

Table 8.8 Data to Be Added into the LoginIn Table

| user_name | pass_word | faculty_id | student_id |
|---|---|---|---|
| ybai | reback | B78880 | NULL |

Table 8.9 Data to Be Added into the Course Table

| course_id | course | credit | classroom | schedule | enrollment | faculty_id |
|---|---|---|---|---|---|---|
| CSC-132B | Introduction to Programming | 3 | TC-302 | T-H: 1:00-2:25 PM | 21 | B78880 |
| CSC-234A | Data Structure & Algorithms | 3 | TC-302 | M-W-F: 9:00-9:55 AM | 25 | B78880 |
| CSE-434 | Advanced Electronics Systems | 3 | TC-213 | M-W-F: 1:00-1:55 PM | 26 | B78880 |
| CSE-438 | Advd Logic & Microprocessor | 3 | TC-213 | M-W-F: 11:00-11:55 AM | 35 | B78880 |

Table 8.10 Data to Be Added into the StudentCourse Table

| s_course_id | student_id | course_id | credit | major |
|---|---|---|---|---|
| 1005 | J77896 | CSC-234A | 3 | CS/JS |
| 1009 | A78835 | CSE-434 | 3 | CE |
| 1014 | A78835 | CSE-438 | 3 | CE |
| 1016 | A97850 | CSC-132B | 3 | ISE |
| 1017 | A97850 | CSC-234A | 3 | ISE |

F. The returned value from calling the ExecuteNonQuery() method is exactly equal to the number of rows that have been successfully deleted from our sample database. If this value is zero, which means that no row has been deleted or affected from our database and this data deleting is failed, a warning message is displayed. Otherwise if a nonzero value is returned, at least one row in our database has been deleted, and this data deleting is successful.

G. A cleaning operation is performed to clean up the contents of all textbooks that stored the deleted faculty information.

At this point, we finished all coding operations to delete data in the SQL Server database via Web pages. Before we can run the project to test this deleting function, make sure that the starting page is the Login page. After the project runs, enter the suitable username and password to complete the Login process. Then open the Faculty page by clicking on the Faculty Information item from the Selection page, keep the default faculty Ying Bai selected from the combobox control, and then click on the Select button to retrieve and display this faculty’s information.

Click on the Delete button to delete this faculty record from our database. To confirm this data deleting, keep the deleted faculty member Ying Bai selected in the combobox control ComboName, and click on the Select button to try to retrieve this deleted faculty information. A warning message: “No matched faculty found!” is displayed to indicate that this faculty member has been deleted from our sample database.

Another way to confirm this data deleting is to open our sample database and find that all records related to this deleted faculty, as shown in Tables 8.7 to 8.10, have been deleted from our database. Yes, our data deleting action is successful.