| user_name | pass_word |
| :--- | :--- |
| ajade | tryagain |
| awoods | smart |
| bvalley | see |
| hsmith | try |
| jerica | excellent |

| user_name | gpa | credits | student_id |
| :--- | :--- | :--- | :--- |
| ajade | 3.26 | 108 | A97850 |
| awoods | 3.57 | 116 | A78835 |
| bvalley | 3.52 | 102 | B92996 |
| hsmith | 3.87 | 78 | H10210 |
| jerica | 3.95 | 127 | J77896 |

Figure 2.2 One-to-one relationship in the LogIn and the Student tables.

| faculty_id | faculty_name | office |
| :--- | :--- | :--- |
| AS2990 | Black Anderson | MTC-218 |
| A77587 | Debbie Angles | MTC-320 |
| B66750 | Alice Brown | MTC-257 |
| B78880 | Ying Bai | MTC-211 |
| B86590 | Satish Bhalla | MTC-214 |
| H99118 | Jeff Henry | MTC-336 |
| J33486 | Steve Johnson | MTC-118 |
| K69880 | Jenney King | MTC-324 |

| course_id | course | faculty_id |
| :--- | :--- | :--- |
| CSC-132A | Introduction to Programming | J33486 |
| CSC-132B | Introduction to Programming | B78880 |
| CSC-230 | Algorithms & Structures | A77587 |
| CSC-232A | Programming I | B66750 |
| CSC-232B | Programming I | A77587 |
| CSC-233A | Introduction to Algorithms | H99118 |
| CSC-233B | Introduction to Algorithms | K69880 |
| CSC-234A | Data Structure & Algorithms | B78880 |

Figure 2.3 One-to-many relationship between Faculty and Course tables.

faculty_id in the Course table, student_id in the Student table and student_id in the StudentCourse table, course_id in the Course table and course_id in the StudentCourse table (Figure 2.3).

+   - A many-to-many (M:N) relationship occurs when one instance of entity A is associated with zero, one, or many instances of entity B. And when one instance of entity B is associated with zero, one, or many instance of entity A. For example, a student may take many courses and one course may be taken by more than one student (Figure 2.4).

In the CSE_DEPT database, a many-to-many relationship can be realized by using the third table. For example, in this case, the StudentCourse that works as the third table, set a many-to-many relationship between the Student and the Course tables.

This database design assumes that the course table only contains courses taught by all faculty members in this department for one semester. Therefore each course can only be taught by a unique faculty. If one wants to develop a Course table that contains courses taught by all faculty in more than one semester, the third table, say FacultyCourse table, should be created to set up a many-to-many relationship between the Faculty and the Course table since one course may be taught by a different faculty member for the different semesters.

The relationships in the CSE_DEPT database are summarized in Figure 2.5.