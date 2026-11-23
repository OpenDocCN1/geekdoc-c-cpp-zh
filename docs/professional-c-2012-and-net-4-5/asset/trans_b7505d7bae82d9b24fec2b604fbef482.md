

接下来，你需要指示将使用 System.IO 命名空间：

```
using System;
using System.IO;
using System.Windows.Forms;
```

你需要在本章中对所有与文件系统相关的示例都这样做，但其余示例中并未明确显示这部分代码。然后你向主窗体添加一个成员字段：

```
public partial class Form1 : Form
{
    private string currentFolderPath;
}
```

currentFolderPath 存储列表框中显示内容的文件夹路径。

现在你需要为用户生成的事件添加事件处理程序。可能的用户输入如下：

- 用户单击“显示”按钮——你需要确定用户在主文本框中输入的是文件路径还是文件夹路径。如果是文件夹，则在列表框中列出该文件夹的文件和子文件夹。如果是文件，则仍需对包含该文件的文件夹执行此操作，但还需在下方文本框中显示文件属性。
- 用户单击“文件”列表框中的文件名——在下方文本框中显示此文件的属性。
- 用户单击“文件夹”列表框中的文件夹名——清除所有控件，然后在列表框中显示此子文件夹的内容。
- 用户单击“上一级”按钮——清除所有控件，然后在列表框中显示当前选定文件夹的父文件夹的内容。

在查看事件处理程序的代码之前，以下是完成所有工作的方法的代码。首先，你需要清除所有控件的内容。此方法不言自明：

```
protected void ClearAllFields()
{
    listBoxFolders.Items.Clear();
    listBoxFiles.Items.Clear();
    textBoxFolder.Text = "";
    textBoxFileName.Text = "";
    textBoxFileName.Text = "";
    textBoxCreationTime.Text = "";
    textBoxLastAccessTime.Text = "";
    textBoxLastWriteTime.Text = "";
    textBoxFileSize.Text = "";
}
```

接下来，你定义一个名为 DisplayFileInfo 的方法，用于处理在文本框中显示给定文件信息的过程。该方法接受一个参数，即文件的完整路径名（作为 String），然后根据此路径创建一个 FileInfo 对象：

```
protected void DisplayFileInfo(string fileFullName)
{
    FileInfo theFile = new FileInfo(fileFullName);

    if (!theFile.Exists)
        throw new FileNotFoundException("File not found: " + fileFullName);

    textBoxFileName.Text = theFile.Name;
    textBoxCreationTime.Text = theFile.CreationTime.ToLongTimeString();
    textBoxLastAccessTime.Text = theFile.LastAccessTime.ToLongDateString();
    textBoxLastWriteTime.Text = theFile.LastWriteTime.ToLongDateString();
    textBoxFileSize.Text = theFile.Length.ToString() + " bytes";
}
```

请注意，如果在指定位置找不到文件，你会采取抛出异常的预防措施。异常本身将在调用例程（即某个事件处理程序）中处理。最后，你定义一个名为 DisplayFolderList() 的方法，用于在两个列表框中显示给定文件夹的内容。文件夹的完整路径名作为参数传递给此方法：

```
protected void DisplayFolderList(string folderFullName)
{
    DirectoryInfo theFolder = new DirectoryInfo(folderFullName);
    if (!theFolder.Exists)
    {
        throw new DirectoryNotFoundException("Folder not found: " + folderFullName);
    }
    ClearAllFields();
    textBoxFolder.Text = theFolder.FullName;
    currentFolderPath = theFolder.FullName;
    // list all subfolders in folder
    foreach(DirectoryInfo nextFolder in theFolder.GetDirectories())
    {
        listBoxFolders.Items.Add(nextFolder.Name);
    }
    // list all files in folder
    foreach(FileInfo nextFile in theFolder.GetFiles())
    {
        listBoxFiles.Items.Add(nextFile.Name);
    }
}
```

管理用户单击“显示”按钮时触发的事件的事件处理程序是最复杂的，因为它需要处理用户在文本框中输入的文本的三种不同可能性。例如，它可能是文件夹的路径名、文件的路径名，或者都不是：

```
protected void OnDisplayButtonClick(object sender, EventArgs e)
{
    try
    {
        string folderPath = textBoxInput.Text;
        DirectoryInfo theFolder = new DirectoryInfo(folderPath);
        if (theFolder.Exists)
        {
            DisplayFolderList(theFolder.FullName);
            return;
        }
        FileInfo theFile = new FileInfo(folderPath);
        if (theFile.Exists)
        {
            DisplayFolderList(theFile.Directory.FullName);
            int index = listBoxFiles.Items.IndexOf(theFile.Name);
            listBoxFiles.SetSelected(index, true);
            return;
        }
        throw new FileNotFoundException("There is no file or folder with "
            + "this name: " + textBoxInput.Text);
    }
    catch(Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

此代码通过实例化 DirectoryInfo 和 FileInfo 实例并检查每个对象的 Exists 属性，来确定提供的文本是表示文件夹还是文件。如果都不存在，则抛出异常。如果是文件夹，则调用 DisplayFolderList 来填充列表框。如果是文件，则需要填充列表框并处理显示文件属性的文本框。处理此情况的方法是先填充列表框。然后你以编程方式在“文件”列表框中选择相应的文件名。这与用户选择该项的效果完全相同——它会引发项选定事件。然后你可以简单地退出当前事件处理程序，因为明确知道项选定事件处理程序将立即被调用以显示文件属性。

以下代码是在“文件”列表框中选择某项时（无论是由用户选择还是如前所述以编程方式选择）调用的事件处理程序。它只是构造所选文件的完整路径名，并将其传递给前面介绍的 DisplayFileInfo 方法：

```
protected void OnListBoxFilesSelected(object sender, EventArgs e)
{
    try
    {
        string selectedString = listBoxFiles.SelectedItem.ToString();
        string fullPathName = Path.Combine(currentFolderPath, selectedString);
        DisplayFileInfo(fullPathName);
    }
    catch(Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

“文件夹”列表框中文件夹选择的事件处理程序的实现方式非常相似，只不过在此情况下你会调用 DisplayFolderList 来更新列表框的内容：

```
protected void OnListBoxFoldersSelected(object sender, EventArgs e)
{
    try
    {
        string selectedString = listBoxFolders.SelectedItem.ToString();
        string fullPathName = Path.Combine(currentFolderPath, selectedString);
        DisplayFolderList(fullPathName);
    }
    catch(Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

最后，当单击“上一级”按钮时，也必须调用 DisplayFolderList，只不过这次你需要获取当前显示文件夹的父文件夹路径。这是通过 FileInfo.DirectoryName 属性完成的，该属性返回父文件夹路径。

```
protected void OnUpButtonClick(object sender, EventArgs e)
{
    try
    {
        string folderPath = new FileInfo(currentFolderPath).DirectoryName;
        DisplayFolderList(folderPath);
    }
    catch(Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

## 移动、复制和删除文件

如前所述，移动和删除文件或文件夹是通过 FileInfo 和 DirectoryInfo 类的 MoveTo 和 Delete 方法完成的。File 和 Directory 类上的等效方法分别是 Move 和 Delete。FileInfo 和 File 类还分别实现了 CopyTo 和 Copy 方法。但是，不存在用于复制完整文件夹的方法——你需要通过复制文件夹中的每个文件来实现。

使用所有这些方法都非常直观——你可以在 SDK 文档中找到详细说明。本节通过在 File 类上调用静态 Move、Copy 和 Delete 方法的特定情况，说明了它们的用法。为此，你将基于之前的 FileProperties 示例并调用其 FilePropertiesAndMovement 方法。此示例的额外功能是：每当显示文件属性时，应用程序都会为你提供删除该文件，或将该文件移动或复制到另一个位置的选项。

### FilePropertiesAndMovement 示例

图 24-4 显示了新示例应用程序的用户界面。

可以看出，FilePropertiesAndMovement 在外观上与 FileProperties 相似，只是窗口底部有一组三个按钮和一个文本框。这些控件仅在示例实际显示文件属性时启用；其他所有时间都处于禁用状态。现有控件也被稍微压缩了一些，以防止主窗体过大。当显示所选文件的属性时，FilePropertiesAndMovement 会自动将该文件的完整路径名放在底部文本框中供用户编辑。用户随后可以单击任何按钮对文件执行操作。当他们这样做时，会显示一个包含用户执行操作的消息框（参见图 24-5）。

当用户单击“是”按钮时，操作将被启动。用户可以采取的某些操作会导致显示不正确。例如，如果用户移动或删除文件，显然无法继续在同一位置显示该文件的内容。此外，如果在同一文件夹中更改文件名，显示也会过时。在这些情况下，FilePropertiesAndMovement 会重置其控件，仅显示文件操作后文件所在的文件夹。

![](img/9fdff676649c44eb6299d9627f96c2c3_731_0.png)

图 24-4

![](img/9fdff676649c44eb6299d9627f96c2c3_731_1.png)

图 24-5

