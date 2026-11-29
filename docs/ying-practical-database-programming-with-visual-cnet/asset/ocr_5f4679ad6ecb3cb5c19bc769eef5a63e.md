The queried course_id is displayed in the CourseList box, and the detailed course information for each course can be displayed in five textboxes when the user clicks on the associated course_id from the CourseList box.

Now return to the Course Form window by clicking on the View Designer button, and double-click on the Select button to open its Click method and enter the codes shown in Figure 5.91 into this method.

The coding of this part is very similar to the one we did for the Select button Click method in the Faculty form. Let's see how this piece of code works.

+   A. Two query strings are used for this data query. The first is used to find the faculty_id based on the faculty name from the Faculty table. The second is used to retrieve all course_id from the Course table. The course table has seven columns but we only need six of them. There are six query items related to six columns: course_id, course, credit, classroom, schedule, and the enrollment. The course_id column contains the course_id that will be displayed in the CourseList box, and the other five items will be displayed in five textboxes as the detailed information for selected course_id. The faculty_id is used as the criteria to query the desired course information for the selected faculty.

+   B. The necessary instances and data components are also created at this part to aid with the data query task. Two sets of objects, which include DataAdapters, Commands, and DataTables, are declared, and one set is for the Faculty table and the other set is for the Course table. The DataReader object is used for the data querying using the DataReader method, and the DataRow object is used to reserve the returned row from the Faculty table. The string variable strFacultyID is used to hold the queried faculty_id from the Faculty table.

+   C. Then the first Command object, accCmdFaculty, is initialized by assigning it with the Connection instance, Command type, and the query string. The dynamic parameter Param1 is obtained from the Faculty Name combobox in which the faculty name will be selected by the user as the project runs.

+   D. The completed Command object accCmdFaculty is assigned to the SelectCommand property of the FacultyDataAdapter, which is ready to make query by using the Fill() method.

+   E. The Fill() method is executed to fill the faculty data table named accFacultyTable, and it is used to find the faculty_id that is matched to the selected faculty name from ComboName in the CourseForm from the Faculty table.

+   F. By checking the Count property, we can confirm whether this Fill is successful or not. If the value of this property is greater than 0, which means that at least one row has been selected and filled into the Faculty table, the returned first row or the only row, accFacultyTable.Rows[0], is assigned to the DataRow object rowFaculty. Then the first column in that row, rowFaculty[0], which is the matched faculty_id, is converted to string and saved to the strFacultyID variable that will be used later.

+   G. An error message will be displayed if this Fill() has failed.

+   H. Next the next Command object accCmdCourse is initialized and the dynamic parameter @Param2 is replaced by the real parameter faculty_id obtained from the first query we did above.

+   I. As we did for the Faculty form, the user can make a choice among three query methods: DataAdapter, DataReader, and LINQ to DataSet. If the user selects the DataAdapter method, the built command object in step H will be assigned to the SelectCommand property of the CourseDataAdapter and the Fill() method of the DataAdapter will be executed to fill the Course table, accCourseTable.