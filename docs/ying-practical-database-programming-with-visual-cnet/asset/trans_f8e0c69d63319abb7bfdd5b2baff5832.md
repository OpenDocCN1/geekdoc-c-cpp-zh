

我们不想创建 Faculty Form 类的新实例，而是想使用 Faculty Form 类的当前实例。因此，将当前实例名称作为参数传递给该方法。

对 Faculty Form 的最后一次修改是 FindName() 方法。该方法用于根据所选的教师姓名选择并显示有效的教师图像。

## 6.6.5.2 插入新教师照片

FindName() 方法的功能是根据“教师姓名”文本框中所选的教师成员，识别并显示现有教师和新插入教师的照片。当从“插入教师表单”窗口插入新教师时，该教师照片存在三种可能情况：

- 1. “插入教师表单”窗口中的“教师照片”复选框 chkPhoto 未被选中，这意味着用户插入了新教师，但该插入操作未附带任何照片。
- 2. “教师照片”复选框已被选中，且“照片位置”为默认位置。
- 3. “教师照片”复选框已被选中，且“照片位置”文本框中包含有效的照片位置。

对于第一种情况，当单击“选择”按钮并执行验证过程时，将显示一个 MessageBox 以指示未找到所选教师的教师照片。在第二种情况下，教师照片文件位于当前项目可执行文件 SQLInsertRTObject.exe 所在的文件夹中。在本应用程序中，该路径为 C:\Chapter 6\SQLInsertRTObject\SQLInsertRTObject\bin\Debug。第三种情况表示教师照片位于指定位置。

根据上述分析，我们只需修改该方法中选择分支部分的代码，这意味着无法为所选教师找到匹配的教师照片文件。这很合理，因为新插入教师的照片文件尚未添加到 Switch ... Case 块中。

打开此方法并浏览到选择分支部分，对该部分执行以下修改，如图 6.56 所示。

让我们来看看这段修改后的代码，了解它的工作原理。

- A. 在 if 块下添加了一个 else 分支，用于处理找不到匹配教师照片的情况。
- B. 将拉伸模式 StretchImage 赋值给 PhotoBox 的 SizeMode 属性，以调整教师照片的大小并使其与 PhotoBox 的大小匹配。
- C. 如果发生上述第二种情况，教师照片文件位于默认位置，存储在“插入教师表单”窗口 txtPhotoName 文本框中的教师照片文件名将赋值给字符串变量 strName，并执行 FromFile() 方法来显示此照片。
- D. 如果发生上述第三种情况，教师照片文件位于存储在“插入教师表单”窗口 txtPhotoLocation 文本框中的指定位置。使用连接运算符 + 将该位置与教师照片文件名组合，并将组合结果赋值给字符串变量 strName。同样，执行 FromFile() 方法来显示此照片。

```
If strName = "No Match" Then
{
  PhotoBox.SizeMode = PictureBoxSizeMode.StretchImage;
  PhotoBox.Image = System.Drawing.Image.FromFile(strName);
}
else // added in oct 23, 2008
  PhotoBox.SizeMode = PictureBoxSizeMode.StretchImage;
  if ((InsertFaculty.chkPhoto.Checked == true) && (InsertFaculty.txtPhotoLocation.Text =="Default Location"))
  {
    strName = InsertFaculty.txtPhotoName.Text;
    PhotoBox.Image = System.Drawing.Image.FromFile(strName);
  }
  if ((InsertFaculty.chkPhoto.Checked == true) && (InsertFaculty.txtPhotoLocation.Text != "Default Location"))
  {
    strName = InsertFaculty.txtPhotoLocation.Text + "\\" + InsertFaculty.txtPhotoName.Text;
    PhotoBox.Image = System.Drawing.Image.FromFile(strName);
  }
  return strName;
```

图 6.56 对 FindName 方法的修改。

现在我们已完成对 Faculty Form 的修改。接下来，让我们对“插入教师表单”窗口的代码进行修改。

## 6.6.5.3 对“插入教师表单”窗口的修改

此部分的修改包含以下步骤。

- 1. 声明 Faculty Form 类的字段级名义实例 Faculty_Form。所谓名义实例，是指我们只声明此实例而不为其分配任何内存空间。这与使用关键字 new 创建新实例不同。我们需要将图 6.55 中传递的实例后来赋值给此 Faculty_Form。请注意，此实例的访问模式应为 Public，因为在项目运行时，我们需要通过“插入教师表单”对象来访问和使用它。
- 2. 创建一个新方法 setFacultyForm()，如图 6.55 所述，用于保留 Faculty Form 类的当前实例，并将其赋值给步骤 1 中声明的名义实例 Faculty_Form。
- 3. 修改“返回”按钮 Click 方法内部的代码，以调用图 6.54 中所示的 UpdateFaculty() 方法，以更新 Faculty Form 窗口 ComboBox 框中存储的教师成员。这意味着当单击“返回”按钮时，数据插入已完成，下一项工作（数据插入验证）开始。

现在打开“插入教师表单”的代码窗口以执行上述列出的修改。完成后的代码如图 6.57 所示。所有修改后的代码均已加粗突出显示。让我们仔细看看这段修改后的代码，了解它的工作原理。

- A. 声明了 Faculty Form 类的字段级名义实例 Faculty_Form（如上述步骤 1）。
- B. 创建了一个新方法 setFacultyForm()，其访问模式为 Public。

```
public partial class InsertFacultyForm : Form
{
    LoginInfo logForm = new LoginInfo();
    string[] FacultyInfo = new string[7];
    public FacultyForm FacultyForm        // added in nov 16, 2008
    .........
    public void setFacultyForm(FacultyForm facultyForm)    // added in nov 16, 2008
    {
        Faculty_Form = facultyForm;
    }
    .........
    private void cmdBack_Click(object sender, EventArgs e)
    {
        Faculty_Form.ComboName.Items.Clear();    // added in nov 16, 2008
        Faculty_Form.UpdateFaculty();            // added in nov 16, 2008
        Faculty_Form.ComboName.SelectedIndex = 0; // added in nov 16, 2008
        this.Hide();
    }
}
```

## 图 6.57 对“插入教师表单”代码窗口的修改。

- C. 将传递的 Faculty Form 类当前实例 facultyForm 赋值给该名义实例 Faculty_Form。现在，Faculty_Form 是 Faculty Form 类的当前实例。
- D. 在“返回”按钮的 Click 方法中，调用 Clear() 方法以清除 Faculty Form 窗口 ComboName 框中的所有教师成员。此步骤是必要的，因为我们将加载并添加更新后的教师成员到此框中，如果不先执行此清理操作，此框中会显示一些重复的教师成员。
- E. 调用 Faculty Form 窗口中的 UpdateFaculty() 方法，从数据库加载更新后的教师成员并将其添加到 ComboName 框中以进行更新。
- F. 将 SelectedIndex 属性设置为 0，即可选择并显示 ComboName 框中存储的第一个教师成员。

至此，我们已完成数据插入和数据验证任务的所有代码修改。但是，在运行项目以测试这些任务之前，我们必须将教师照片文件存储到所需位置，即默认文件夹或用户选择的文件夹（如果要随该数据插入显示教师照片）。此外，此位置必须与项目运行时输入到“照片位置”文本框中的位置相同。

现在让我们运行项目来测试上述代码的功能。由于我们要为此数据插入添加教师照片，请确保所需的教师照片文件已保存到所需位置。对于此测试，我们要显示一张教师照片，其文件名为 Mhaemd.jpg，我们已将此文件存储在默认文件夹 C:\Chapter 6\SQLInsertRTObject\SQLInsertRTObject\bin\Debug 中。

现在启动项目。项目开始运行后，输入合适的用户名和密码，例如 jenny 和 test，以及登录表单，然后从“选择表单”中选择“教师信息”项目以打开“教师表单”窗口。单击“插入”按钮以打开“插入教师表单”窗口，并将以下信息输入此表单作为新教师信息：

