![](bbox=[0.193, 0.102, 0.68, 0.38])

Figure 5.64 Running status of the Course form.

At this point, we have completed all the coding for the CourseForm. Now let's test our project by running it. Click on the Start button to run our project. Enter ybai and rebak as the username and password for the Login form, and then select the Course Information from the Selection ComboBox, click on OK to open our Course form, which is shown in Figure 5.64.

On the opened CourseForm window, select the default faculty name Ying Bai and click on the Select button to load and fill all courses (course_id) taught by this faculty into the Course table in our DataSet as well as the Course ListBox in this form. The filled course_id is displayed in the Course ListBox, as shown in Figure 5.64.

Now let's go one more step forward by just clicking on course_id from the Course ListBox. Immediately the detailed information about that selected course, including the course, schedule, classroom, credits, and enrollment, will be displayed in the five textbox controls. This makes sense since those five textbox controls have been bound to those five associated columns in the course table in our DataSet. As you click on one course_id from the Course ListBox, effectively you selected and picked up one course record from the Course table. Recall that the Course ListBox is bound to the Course table in our DataSet by using the CourseBindingSource when we perform this data binding in Section 5.14. For the selected course record, five columns of that record have been bound to the five textbox controls in the form, so the data related to those five columns will also be reflected on these five textbox controls. These relationships can be represented and illustrated by connections in Figure 5.65.

You can try to select the LINQ to DataSet method to perform this data query, and the same querying result will be obtained without any problems. This is very interesting, is not it?

Yes! This is the power provided by Visual Studio 2008. By using these Design Tools and Wizards, it is very easy to develop a professional database programming in the Visual C# 2008 environment, and it is fun to develop a database programming in the template of Windows applications.