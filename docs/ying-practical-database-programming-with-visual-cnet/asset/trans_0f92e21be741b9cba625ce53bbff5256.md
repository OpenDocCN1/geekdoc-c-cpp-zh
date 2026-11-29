

- C. 除了系统错误检查外，我们还需要检查任何应用程序错误，这可以通过检查我们 Web Service 项目中基类 SQLInsertBase 所定义的成员数据 SQLInsertOK 的状态来完成。

- D. 如果未检测到错误，将调用用户定义的 ProcessObject() 方法（其详细代码如图 9.65 所示），从返回的实例中提取所有检索到的 course_id，并将它们添加到我们课程页面窗口中的列表框控件 CourseList 中。

- E. 如果用户选择了 DataSet 方法，首先我们需要检查存储在应用程序状态中的 dsFlag，以确保 Web 方法 SQLInsertDataSet() 已经执行过一次，因为我们当前的数据查询需要从 Web 方法 SQLInsertDataSet() 上一次执行返回的 DataSet 中提取所有 course_id。如果此 dsFlag 为 false，则表示该 Web 方法尚未被调用和执行，我们没有任何可用的返回 DataSet。将显示一条警告消息，提醒用户先运行 Web 方法 SQLInsertDataSet()。

- F. 如果 dsFlag 为 true，则 Web 方法 SQLInsertDataSet() 已经执行，并且包含所有 course_id 的返回 DataSet 可用。将执行用户定义的 FillCourseDataSet() 方法，从 Web 方法上一次调用返回的该 DataSet 中提取所有 course_id，并将它们添加到我们客户端页面窗口中的列表框控件。存储在应用程序状态中的全局 DataSet 对象 wsDataSet 作为参数传递给此方法调用。

- G. 最后，将存储在应用程序状态中的 dsFlag 重置为 false。

两个用户定义的方法 ProcessObject() 和 FillCourseListBox() 的详细代码如图 9.65 所示。

让我们仔细看看这段代码，了解它的工作原理。

- A. 这里声明了一个局部字符串变量 errMsg，用于保存稍后要显示和报告的任何错误消息。

![](img/11be9e4dde15044cb2e8250d8afd8922_827_0.png)

图 9.65 ProcessObject 和 FillCourseListBox 方法的代码。

- B. 首先，我们需要检查成员数据 SQLInsertOK，以确保 Web 方法已成功执行。如果是，将调用用户定义的方法 FillCourseListBox()，将返回实例中包含的所有 course_id 填充到我们客户端页面的列表框控件中。

- C. 如果在执行该 Web 方法期间遇到任何错误，将显示一条警告消息。

- D. 在 FillCourseListBox() 方法中，首先创建一个局部整数变量 index，它作为 For 循环的循环计数器，以便从返回的实例中不断提取所有 course_id 并将它们添加到列表框控件中。

- E. 在将任何 course_id 添加到课程列表框控件之前，首先会清空该控件。此过程在显示所有 course_id 时非常重要，否则任何新的 course_id 都会附加到此控件中原始 course_id 的末尾，导致显示结果混乱。

- F. 使用 for 循环从我们基类 SQLInsertBase 中定义的 CourseID[] 数组中不断提取 course_id。请注意此数组的上界和长度。此数组的长度或大小为 10，但此数组的上界为 9，因为该数组的索引从 0 开始，而不是 1。因此，此数组的上界等于此数组的长度减 1。只要 CourseID[index] 的内容不为 null，则该元素或 course_id 将通过使用 Add() 方法添加到列表框控件中。

用户定义的 FillCourseDataSet() 方法的代码如图 9.66 所示。此代码与我们在基于 Windows 的客户端项目 WinClientSQLInsert 中开发的同一方法中的代码相同。您可以将其复制并粘贴到当前项目中。

让我们看看这个子程序中的代码，了解它们的工作原理。

- A. 在此方法的开头声明了一个 DataTable 对象，因为我们需要使用它来稍后从返回的实例执行数据提取以及向列表框控件添加数据。

- B. 首先清空列表框控件 CourseList，以避免多个 course_id 显示混乱。

- C. 通过添加名为 Course 的新数据表来初始化 CourseTable 对象，并将其附加到 DataSet 对象 ds。

```
private void FillCourseDataSet(ref DataSet ds)
{
    DataTable CourseTable = new DataTable();
    CourseList.Items.Clear(); //clean up the course listbox
    CourseTable = ds.Tables["Course"];
    foreach (DataRow CourseRow in CourseTable.Rows)
    {
        CourseList.Items.Add(CourseRow[0].ToString()); //the 1st column is course_id
    }
}
```

图 9.66 FillCourseDataSet 方法的代码。

- D. 使用 foreach 循环从所有返回的行中不断提取第一列（即 course_id 列），并将每个值添加到列表框控件中。需要注意的是，第一列的索引值为 0，而不是 1，因为索引从 0 开始。

接下来，我们需要修改 SelectedIndexChanged 事件方法中的代码，并添加第四个方法 FillCourseDetail()。在继续执行这些任务之前，首先需要从当前项目中删除以下方法，因为我们不需要在此应用程序中使用它们：

- FillCourseReader()
- FillCourseReaderTextBox()
- MapCourseTable()

现在让我们继续进行下一步。

## 9.4.5.3.5 修改 SelectedIndexChanged 方法中的代码

此代码的功能是：当用户从列表控件中单击并选择一个 course_id 时，详细的课程信息（如课程名称、课程表、教室、学分和注册人数）将显示在关联的文本框控件中；也就是说，主要的编码工作是在列表框控件的 SelectedIndexChanged 事件方法内部执行的。因为当用户从列表框控件中单击或选择一个 course_id 时，会触发一个 SelectedIndexChanged 事件，并将该事件传递给关联的 SelectedIndexChanged 事件方法进行处理。

为了获取所选课程的详细信息，将调用我们在 Web Service 项目 WebServiceSQLInsert 中开发的 Web 方法 GetSQLInsertCourse()，该方法将基类 SQLInsertBase 的一个实例返回到我们的客户端项目。详细的课程信息存储在该返回的实例中。

此事件方法中的代码与我们在基于 Windows 的客户端项目 WinClientSQLInsert 中为同一事件方法所做的代码相同。因此，我们可以从该方法复制这些代码，并对其进行少量修改后粘贴到当前项目中。

双击客户端页面窗口中的列表框控件 CourseList，以打开列表框控件的 SelectedIndexChanged 事件方法。然后从我们基于 Windows 的项目 WinClientSQLInsert 中的同一事件方法复制并粘贴这些代码。唯一的修改是那些 MessageBox() 方法，这些方法应替换为 JavaScript 消息 alert()。您完成的 SelectedIndexChanged 事件方法应与图 9.67 中所示一致。修改的部分已以粗体突出显示。

让我们仔细看看这段代码，了解它的工作原理。

- A. 这里创建了我们 Web Service 引用或代理类 wsSQLInsert 的一个实例。该实例充当我们客户端项目与 Web Service 项目中开发的 Web 方法之间的桥梁。同时声明了一个局部字符串变量 errMsg，用于保存稍后要显示和报告的错误消息。

- B. 使用 try...catch 块调用 Web 方法 GetSQLInsertCourse()，将列表框控件中选定的 course_id 作为参数来执行此课程信息检索。选定的 course_id 存储在 CourseList 控件的 Text 属性中。如果在执行此 Web 方法期间遇到任何错误，将显示一条异常消息。

```
protected void CourseList_SelectedIndexChanged(object sender, EventArgs e)
{
    WS_SQLInsert.WebServiceSQLInsert wsSQLInsert = new WS_SQLInsert.WebServiceSQLInsert();
    string errMsg;
    try
    {
        wsSQLResult = wsSQLInsert.GetSQLInsertCourse(CourseList.Text);
    }
    catch (Exception err)
    {
        errMsg = "The Web service is wrong." + err.Message;
        Response.Write("<script>alert('" + errMsg + "');</script>");
    }
    if (wsSQLResult.SQLInsertOK == false)
    {
        Response.Write("<script>alert('" + wsSQLResult.SQLInsertError + "');</script>");
    }
    FillCourseDetail(ref wsSQLResult);
}
```

图 9.67 SelectedIndexChanged 方法的修改后代码。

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

图 9.68 FillCourseDetail 方法的代码。

- C. 除了系统执行的错误检查外，我们还需要通过检查基类 SQLInsertBase 中的成员数据 SQLInsertOK 来执行我们的异常检查。如果此数据值为 false，则表示在运行此 Web 方法期间发生了应用程序错误，将显示一条错误消息以指示这种情况。

- D. 如果一切正常，将执行用户定义的方法 FillCourseDetail()，从返回的实例中提取详细的课程信息，并将其分配给我们客户端页面窗体中每个关联的文本框控件。

FillCourseDetail() 方法的详细代码如图 9.68 所示。这段代码与我们在基于 Windows 的客户端项目 WinClientSQLInsert 中同一方法开发的代码相同。您可以将其复制并粘贴到此项目中。

此代码的功能简单直接，没有技巧。每个课程数据都从返回的实例中提取，并分配给我们客户端页面窗口中关联的文本框控件。

## 9.4.5.3.6 修改 Back 按钮的 Click 方法中的代码

最后的修改是更改 Back 按钮的 Click 方法中的代码。当单击此按钮时

