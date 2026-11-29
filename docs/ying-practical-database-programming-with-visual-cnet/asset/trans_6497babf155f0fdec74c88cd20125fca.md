

## 6.2.8 使用 TableAdapter.Insert 方法开发插入数据的代码

通过单击“解决方案资源管理器”窗口中的“查看设计器”按钮打开“插入教师”窗体的图形用户界面，然后双击“插入”按钮以打开其 Click 方法，并将图 6.11 所示的代码添加到此方法中。

请回顾，我们已在第 6.2.5.2 节为此方法创建了一些代码以执行数据验证。因此，这些代码在背景中以阴影标出。

让我们来看看这段代码是如何工作的。

- A. 此处声明了一个名为 intInsert 的局部整数变量，用于保存 TableAdapter.Insert() 方法执行后返回的值。返回的整数值指示已成功插入或影响到数据库的记录数，可用于判断此数据插入是否成功。返回值为零表示没有记录被添加或影响到数据库；换句话说，此插入已失败。

- B. 如果用户选择了 TableAdapter Insert 方法来执行此数据插入，则将调用我们在上一节中使用 TableAdapter 查询配置向导构建的查询函数 InsertFaculty() 来完成此数据插入。用户在七个文本框中输入的关于新插入教师的七条新信息将被插入到数据库的 Faculty 表中。

```
private void cmdInsert_Click(object sender, EventArgs e)
{
    int chk = 0; intInsert = 0;
    CreateFacultyCollection();
    chk = CheckFacultyCollection();
    if (chk == 0)
    {
        MessageBox.Show("OK, No problem and no TextBox is empty...");
        if ((chkPhoto.Checked == true && (txtPhotoName.Text == "" || txtPhotoLocation.Text == ""))
            || (chkPhoto.Checked == false && txtPhotoName.Text == ""))
        {
            comboMethod.Text = "TableAdapter Insert";
            intInsert = facultyTableAdapter.InsertFaculty(txtID.Text, txtName.Text, txtOffice.Text,
                txtPhone.Text, txtCollege.Text, txtTitle.Text, txtEmail.Text);
        }
        else
        {
            // coding for the second method TableAdapter Update().....
        }
        if (intInsert != 0) // data insertion is successful
        {
            cmdCancel.PerformClick(); // clear up all faculty information
            cmdInsert.Enabled = false; // disable the Insert button to avoid the duplicated insertion
        }
        else
        {
            MessageBox.Show("The data insertion is failed");
            cmdInsert.Enabled = true; // enable the Insert button to allow the insertion
        }
    }
    RemoveFacultyCollection(); // remove all textboxes from the collection
}
```

图 6.11 插入按钮 Click 方法的修改后代码。

- C. 如果用户选择了 TableAdapter.Update() 方法来执行此数据插入，则应通过调用该方法来执行数据插入。此方法的代码将在下一节中讨论。

- D. 如果此数据插入成功，返回的整数值将反映已正确插入到数据库中的记录数。如步骤 A 中所述，非零返回值表示此插入成功。将模拟单击“取消”按钮，以触发该按钮的 Click 方法，从六个文本框中清除所有已插入的教师信息，以便为下一次数据插入做好准备。

- E. 如果 intInsert 返回零，则此数据插入失败。将显示带有警告消息的 MessageBox 以向用户指示此情况。我们需要强调的一点是，在执行数据插入时，相同的数据只能插入到数据库一次，数据库不允许对同一数据项进行多次插入。为避免多次插入，在此应用程序中（实际上在大多数流行应用程序中），一旦记录成功插入，我们需要禁用“插入”按钮（请参阅步骤 D）。如果插入失败，我们需要恢复或重新启用“插入”按钮，以允许用户稍后尝试另一次插入。

![](img/11be9e4dde15044cb2e8250d8afd8922_483_0.png)

大多数数据库（包括 Microsoft Access、SQL Server 和 Oracle）都不允许将相同的数据项多次插入到数据库中。每个数据项或记录只能添加或插入到数据库一次。换句话说，数据库中不能添加或存在重复记录。数据库中的每条记录都必须是唯一的。避免此情况的常用方法是在一次插入完成后禁用“插入”按钮。

从上述解释可知，在插入成功完成后禁用“插入”按钮，是避免将相同数据项多次插入数据库的好方法。一个问题出现了：如果我们稍后想插入其他不同的新记录，这个按钮何时以及如何才能重新启用？解决这个问题的答案是开发另一种方法来处理此问题。请思考一下。当我们想要将新的不同数据项插入数据库时，首先必须将每条新教师信息输入到每个关联的文本框中，例如 txtID、txtName、txtOffice、txtPhone、txtTitle、txtCollege 和 txtEmail。换句话说，只要文本框的内容发生更改，这意味着已插入一条新的不同记录，我们就应该在那一刻启用“插入”按钮，以允许用户执行此新插入。Visual C#.NET 确实为文本框控件提供了一个名为 TextChanged 的事件及其关联方法。因此，只要发生 TextChanged 事件，我们就可以使用此事件和方法来启用“插入”按钮。嗯，又一个问题出现了：我们应该使用哪个文本框的 TextChanged 事件来触发关联方法，以启用“插入”按钮并允许用户插入新记录？任何文本框的 TextChanged 事件都能做到吗？要回答这个问题，我们需要回顾数据库中的数据问题。如您所知，在我们的示例数据库 CSE_DEPT（实际上是我们的 Faculty 数据表）中，它是根据主键来标识记录的。换句话说，只有主键不同的记录才被视为不同的记录。因此，我们问题的解决方案是：如果存储主键的文本框的内容发生更改，在本例中是存储 faculty_id 的 txtID，则意味着将插入一条新记录。当这种情况发生时，应触发该文本框的 TextChanged 方法以启用“插入”按钮。

![](img/11be9e4dde15044cb2e8250d8afd8922_484_0.png)

图 6.12 TextChanged 方法的代码。

要打开文本框 txtID 的 TextChanged 方法，请通过单击“解决方案资源管理器”窗口中的“查看设计器”按钮打开“插入教师”窗体窗口的图形用户界面，然后双击 txtID（教师 ID）文本框以打开其 TextChanged 方法。将图 6.12 所示的代码输入到此方法中。

此方法的代码很简单：当 txtID TextChanged 事件发生时，通过将该按钮的 Enabled 属性设置为 true 来启用“插入”按钮。

既然我们已完成第一种数据插入方法的代码编写，让我们继续为第二种方法 TableAdapter.Update 方法编写代码。

## 6.2.9 使用 TableAdapter.Update 方法开发插入数据的代码

当数据驱动的应用程序使用 DataSet 存储数据时（如我们在本应用程序中使用 CSE_DEPTDataSet 所做的那样），可以使用 TableAdapter.Update() 方法将新记录插入或添加到数据库中。

要使用此方法将新记录插入数据库，需要两个步骤：

- 1. 将新记录添加到 DataSet 中所需的数据表；例如，在本应用程序中，即 DataSet CSE_DEPTDataSet 中的 Faculty 表。

- 2. 调用 TableAdapter.Update() 方法，将 DataSet 中数据表的新添加记录更新到数据库中的数据表。要更新的数据量可以通过在 Update() 方法中传递不同的参数来控制，可以是整个 DataSet、一个 DataTable、一个 DataRow 数组或一个单个 DataRow。

现在让我们根据这两个步骤开发代码，使用此方法插入数据。重新打开“插入教师”窗体窗口的图形用户界面，并双击“插入”按钮以打开其 Click 方法。我们已在上一节中为此方法开发了大部分代码，现在需要添加代码以执行第二种数据插入方法。浏览到 else 块（图 6.11 中的步骤 E），并将图 6.13 所示的代码输入到此块中。

为区分新代码和先前添加的旧代码，所有旧代码均以阴影标出。

让我们仔细看看这段新插入的代码，了解它是如何工作的。

- A. 首先，我们需要声明 DataRow 类的一个新对象。每个 DataRow 对象都可以映射到数据表中的实际行。由于我们正在使用 DataSet 来管理本项目中的所有数据表，因此必须在 DataRow 对象前加上 DataSet 前缀。此外，我们需要在 Faculty 数据表中创建一行，FacultyRow 被选为 DataRow 类。

