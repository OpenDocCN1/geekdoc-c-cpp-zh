![](bbox=[0.1, 0.1, 0.82, 0.32])

| faculty_id | faculty_name | office | phone | college | title | email |
|---|---|---|---|---|---|---|
| B78880 | Ying Bai | MTC-211 | 750-378-1148 | Florida Atlantic University | Associate Professor | ybai@college.edu |

| user_name | pass_word | faculty_id | student_id |
|---|---|---|---|
| ybai | back | B78880 | NULL |

| course_id | course | credit | classroom | schedule | enrollment | faculty_id |
|---|---|---|---|---|---|---|
| CSC-132B | Introduction to Programming | 3 | TC-302 | T-Th: 1:00-2:25 PM | 21 | B78880 |
| CSC-234A | Data Structure & Algorithms | 3 | TC-302 | M-W-F: 9:00-9:55 AM | 25 | B78880 |
| CSE-434 | Advanced Electronics Systems | 3 | TC-213 | M-W-F: 1:00-1:55 PM | 26 | B78880 |
| CSE-438 | Advd Logic & Microprocessor | 3 | TC-213 | M-W-F: 11:00-11:55 AM | 35 | B78880 |

| s_course_id | student_id | course_id | credit | major |
|---|---|---|---|---|
| 1005 | J77896 | CSC-234A | 3 | CS/IS |
| 1009 | A78835 | CSE-434 | 3 | CE |
| 1014 | A78835 | CSE-438 | 3 | CE |
| 1016 | A97850 | CSC-132B | 3 | ISE |
| 1017 | A97850 | CSC-234A | 3 | ISE |

the child tables. Follow the table order in Figure 7.18 and refer to Sections 2.10.1 to 2.10.3 in Chapter 2 and Tables 7.3, 7.4, 7.5 and 7.6 to complete this record's recovery.

A completed project SQLUpdateDeleteRObject can be found from the folder DBProjects(Chapter 7 located at the accompanying ftp site (see Chapter 1).