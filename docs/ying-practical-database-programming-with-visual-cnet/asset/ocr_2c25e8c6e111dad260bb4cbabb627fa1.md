![](bbox=[0.106, 0.103, 0.814, 0.377])

Figure 5.179 Opened Body page of the package.

![](bbox=[0.106, 0.44, 0.814, 0.742])

Figure 5.180 Coding for the Body part of the package.

dure needs to use a local variable facultyId, and this variable will work as an intermediate variable to hold the returned faculty_id from the first query, which is located at line 6.
Starting from BEGIN, our real SQL statements are included in lines 6 and 7. The first query is to get the faculty_id from the Faculty table based on the input parameter FacultyName, which is the first argument of this procedure. A SELECT ... INTO statement is utilized to temporarily store the returned faculty_id into the intermediate variable facultyId.