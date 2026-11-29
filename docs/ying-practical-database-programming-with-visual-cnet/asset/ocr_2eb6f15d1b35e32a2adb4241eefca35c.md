![](bbox=[0.19, 0.1, 0.9, 0.45])

Figure 9.140 Finished argument list.

```
SELECT faculty_id INTO FacultyID FROM Faculty
WHERE faculty_name = FacultyName;
UPDATE Course SET course=inCourse, credit=inCredit, classroom=inClassroom,
schedule=inSchedule, enrollment=inEnrollment, faculty_id=FacultyID
WHERE course_id=inCourseID;
```

Figure 9.141 Stored procedure body.

attached after the procedure header to indicate that an intermediate query result, faculty_id, will be held by a local variable facultyID declared later.

Two queries are included in this procedure. The first query is used to get the faculty_id from the Faculty table based on the input parameter FacultyName, and the second query is to update a course record based on six input parameters in the Course table. A semicolon must be attached after each PL-SQL statement.

One important issue is that you need to create one local variable FacultyID and attach it after the IS command as shown in line 9 in Figure 9.142, and this coding line has been highlighted with shading. Click on the Edit button to add this local variable with its data type of VARCHAR2(10). This local variable is used to hold the returned faculty_id from the execution of the first query.

Another important issue in arranging the input parameters or arguments in the UPDATE command is that the order of those parameters or arguments must be identical with the order of the columns in the associated data table. For example, in the Course table, the order of the data columns is course_id, course, credit, classroom, schedule, enrollment, and faculty_id. Accordingly, the order of input parameters