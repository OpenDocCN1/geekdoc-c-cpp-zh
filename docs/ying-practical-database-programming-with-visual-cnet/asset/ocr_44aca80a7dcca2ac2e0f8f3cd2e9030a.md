```
protected void CourseList_SelectedIndexChanged(object sender, EventArgs e)
{
    WS_SQLInsert.WebServiceSQLInsert wsSQLInsert = new new WS_SQLInsert.WebServiceSQLInsert();
    string errMsg;
    try
    {
        wsSQLResult = wsSQLInsert.GetSQLInsertCourse(CourseList.Text);
    }
    catch (Exception err)
    {
        errMsg = "Write Web service is wrong." + err.Message;
        Response.Write("<script>alert('" + errMsg + "</script>"); }
    if (wsSQLResult.SQLInsertOK == false)
    {
        Response.Write("<script>alert('" + wsSQLResult.SQLInsertError + "</script>"); }
    FillCourseDetail(ref wsSQLResult);
}
```

Figure 9.67 Modified codes for the SelectedIndexChanged method.

```
private void FillCourseDetail(ref WS_SQLInsert.SQLInsertBase sqlResult)
{
    txtCourseID.Text = CourseList.Text;
    txtCourseName.Text = sqlResult.Course;
    txtSchedule.Text = sqlResult.Schedule;
    txtClassRoom.Text = sqlResult.Classroom;
    txtCredits.Text = sqlResult.Credit.ToString();
    txtRemark.Text = sqlResult.Enrollment.ToString();
}
```

Figure 9.68 Codes for the FillCourseDetail method.

CourseList control. An exception message is displayed if any error is encountered during the execution of this Web method.

+   C. In addition to the error checking performed by the system, we also need to perform our exception checking by inspecting the member data SQLInsertOK in the base class SQLInsertBase. If this data value is false, which means that an application error has occurred during the running of this Web method, an error message is displayed to indicate this situation.

+   D. If everything is fine, the user-defined method FillCourseDetail() is executed to extract the detailed course information from the returned instance and assign it to each associated textbox control in our client page form.

The detailed codes for the FillCourseDetail() method are shown in Figure 9.68. This piece of code is identical with that developed in the same method in our Windows-based client project WinClientSQLInsert. You can copy and paste it into this project.

The function of this coding is straightforward and without tricks. Each piece of course data is extracted from the returned instance and assigned to the associated textbox control in our client page window.

# 9.4.5.3.6 Modify Codes in Back Button's Click Method

The final modification is to change the codes for the Back button's Click method. When this button is clicked on