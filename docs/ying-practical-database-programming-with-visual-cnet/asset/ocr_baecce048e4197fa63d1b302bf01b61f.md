DataBindings property, expand it to the Text subproperty, and perform the following steps to complete this binding:

+   1. Expand the Other Data Sources item.
+   2. Expand the Project Data Sources item.
+   3. Expand the CSE_DEPTDataSet item.
+   4. Expand the Faculty table.
+   5. Select the faculty_id.

Then click on the Course ID textbox to perform the same five steps to perform another data binding. The only difference between this binding and the last one is that after step 3, you need to expand the Course table and select the course_id from that table.

Immediately you can find that five Design Tools have been added into this form, which are CSE_DEPTDataSet, facultyTableAdapter, facultyBindingSource, courseTableAdapter, and courseBindingSource. One point you need to note is that all of them are objects, not classes, and we can directly use them without needing to instantiate them. We need to use them to complete this new course insertion query.

The second method used to trigger and connect those Design Tools in our current form window is to create instances based on the classes provided by Design Tools. To do that, open the Insert button's Click method from the Insert Course Form window, and enter the following codes to create three instances:

```
CSE_DEPTDataSet cSE_DEPTDataSet = new CSE_DEPTDataSet();
```

```
CSE_DEPTDataSetTableAdapters.FacultyTableAdapter facultyTableApt = new CSE_DEPTDataSetTableAdapters.FacultyTableAdapter();
```

```
CSE_DEPTDataSetTableAdapters.CourseTableAdapter courseTableApt = new CSE_DEPTDataSetTableAdapters.CourseTableAdapter();
```

Now we are ready to build our new course insertion query. However, before we can do that using the TableAdapter Query Configuration Wizard, let's first do some coding for the project initialization and data validation.

# 6.3.4 Project Initialization and Validate Data Before Data Insertion

Just as we did for the last sample project, a data validation must be performed before the course information can be inserted into the database. To save time and space, we use a string array to store all course information. In total we have seven pieces of course information: faculty_id, course_id, course title, course schedule, course classroom, course credits, and course enrollment, and all of these pieces of information should be entered by the user into seven textboxes as the project runs. Also the combobox Faculty Name should be initialized by adding all faculty members to allow users to make the selection from this box as the project runs, too.

To do these jobs, open the constructor of the Insert Course Form, and then enter the codes into this constructor shown in Figure 6.26.