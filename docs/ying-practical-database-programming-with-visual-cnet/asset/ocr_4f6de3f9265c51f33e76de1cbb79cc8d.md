![](bbox=[0.19, 0.1, 0.55, 0.35])

Figure 6.25 Completed Insert Course Form window.

+   * AcceptButton: cndInsert (select the Insert button as the default button)
+   * StartPosition: CenterScreen (locate the form in the center of the screen when it runs)

Your finished Insert Course Form should match the one shown in Figure 6.25.

The order of the TabIndex values we created in Table 6.3 makes the Faculty Name combobox the default one, and it allows users to directly select the faculty name without click on that box first.

Next we need to trigger and connect the Design Tools provided by Visual Studio, and we will use them to facilitate our new course insertion query in this project. Two methods can be used to perform this Design Tools' trigger and connection.

# 6.3.3 Trigger and Connect to Visual Studio Design Tools

The first method is to perform a data binding between objects in the Insert Course Form window and data columns in the associated data tables in the database. As long as any object has been bound to a column in a selected table in our database, all Design Tools, such as DataSet, BindingSource, and TableAdapter, can be triggered and connected to our current form window. In this study, two textboxes, Faculty ID and Course ID, in the Insert Course Form window and two associated columns, faculty_id in the Faculty table and course_id in the Course table, will be bound together to trigger and connect the Design Tools to help us perform this data insertion.

As we know, there is no faculty_name column in the Course table, and the only relationship between the faculty and course in the Course table is the faculty_id. Therefore we need to perform two queries to do this course insertion: (1) get the faculty_id from the Faculty table based on selected faculty name, and (2) insert a new course record based on the faculty_id obtained from query (1).

Now let's perform the data binding for these two textboxes in the Insert Course Form window with two related columns in the two tables to trigger Design Tools. Click on the Faculty ID textbox from the Insert Course Form window to select it and go to the