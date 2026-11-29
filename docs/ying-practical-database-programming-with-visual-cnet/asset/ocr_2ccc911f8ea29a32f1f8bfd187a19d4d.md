```
namespace SQLInsertWizard
{
    public partial class CourseForm : Form
    {
        InsertCourseForm InsertCourse = new InsertCourseForm();
        .........
        private void cmdInsert_Click(object sender, EventArgs e)
        {
            InsertCourse.Show();
        }
    }
}
```

Figure 6.32 Coding for the Insert button's Click method in the Course Form.

![](bbox=[0.192, 0.345, 0.545, 0.6])

Figure 6.33 Running status of the project.

InsertCourse, and then add some codes to the Insert button's Click method to display the InsertCourseForm window as the user clicks on this Insert button from the Course Form window. Open the Course Form window, create a field-level instance of the class InsertCourseForm, which is shown in step A in Figure 6.32, and then double-click on the Insert button to open its Click method. Enter the code shown in step B in Figure 6.32 into this method.

As the Insert button is clicked, a new InsertCourseForm object, InsertCourse, is created and the Show() method is called to display this form window.

Now let's run the project using the first method to test our data insertion by clicking on the Start Debugging button. The running status of the project is shown in Figure 6.33. Enter the suitable username and password, such as jhenry and test, for the Login form, and select the Course Information item from the Selection Form window to open the Course Form window. Then click on the Insert button to open the Insert Course Form window.

At this time, we can only test the first data insertion method—TableAdapter.Insert()—since we have not developed the codes for the second method. Select a faculty