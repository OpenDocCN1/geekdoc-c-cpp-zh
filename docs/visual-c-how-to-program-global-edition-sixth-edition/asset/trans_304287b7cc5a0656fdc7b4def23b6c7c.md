

父节点可以通过单击其左侧的加号框或减号框来展开或折叠。没有子节点的节点没有这些框。TreeView 中的节点是类 TreeNode 的实例。每个 TreeNode 都有一个 Nodes 集合（类型 TreeNodeCollection），其中包含其他 TreeNodes 的列表——即其子节点。parent 属性返回对父节点的引用（如果节点是根节点，则为 null）。图 15.25 和 15.26 列出了 TreeView 和 TreeNode 的常用属性、常用 TreeNode 方法以及一个常用 TreeView 事件。

| TreeView 属性和事件 | 说明 |
| :--- | :--- |
| **常用属性** | |
| CheckBoxes | 指示是否在节点旁边显示复选框。值为 true 时显示复选框。默认值为 false。 |
| ImageList | 指定包含节点图标的 ImageList 对象。ImageList 对象是包含 Image 对象的集合。 |
| Nodes | 将控件中的 TreeNode 集合作为 TreeNodeCollection 返回。它包含方法 Add（添加 TreeNode 对象）、Clear（删除整个集合）和 Remove（删除特定节点）。删除父节点会删除其所有子节点。 |
| SelectedNode | 选定的节点。 |
| **常用事件（事件参数 TreeViewEventArgs）** | |
| AfterSelect | 在选定节点更改后生成。这是控件在设计器中双击时的默认事件。 |

### 图 15.25 | TreeView 属性和事件。

| TreeNode 属性和方法 | 说明 |
| :--- | :--- |
| **常用属性** | |
| Checked | 指示 TreeNode 是否被选中（父 TreeView 的 CheckBoxes 属性必须设置为 true）。 |
| FirstNode | 指定 Nodes 集合中的第一个节点（即树中的第一个子节点）。 |
| FullPath | 指示节点的路径，从树的根开始。 |
| ImageIndex | 指定节点取消选中时显示的图像在 TreeView 的 ImageList 中的索引。 |
| LastNode | 指定 Nodes 集合中的最后一个节点（即树中的最后一个子节点）。 |
| NextNode | 下一个同级节点。 |
| Nodes | 包含在当前节点中的 TreeNode 集合（即当前节点的所有子节点）。它包含方法 Add（添加 TreeNode 对象）、Clear（删除整个集合）和 Remove（删除特定节点）。删除父节点会删除其所有子节点。 |

### 图 15.26 | TreeNode 属性和方法：（第 1 部分，共 2 部分。）

| TreeNode 属性和方法 | 说明 |
| :--- | :--- |
| PrevNode | 上一个同级节点。 |
| SelectedImageIndex | 指定节点选中时使用的图像在 TreeView 的 ImageList 中的索引。 |
| Text | 指定 TreeNode 的文本。 |
| Common Methods | |
| Collapse | 折叠节点。 |
| Expand | 展开节点。 |
| ExpandAll | 展开节点的所有子节点。 |
| GetNodeCount | 返回子节点的数量。 |

### 图 15.26 | TreeNode 属性和方法。（第 2 部分，共 2 部分。）

要以可视方式向 TreeView 添加节点，请单击“属性”窗口中 Nodes 属性旁边的省略号。这将打开 TreeNode 编辑器（图 15.27），它显示一个表示 TreeView 的空树。有用于创建根节点以及添加或删除树的按钮。右侧是当前节点的属性。在此处可以重命名节点。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_669_0.png)

### 图 15.27 | TreeNode 编辑器。

要以编程方式添加节点，首先创建一个根节点。创建一个新的 TreeNode 对象并向其传递要显示的字符串。然后调用 Add 方法将此新 TreeNode 添加到 TreeView 的 Nodes 集合中。因此，要向 TreeView myTreeView 添加根节点，请编写

```
myTreeView.Nodes.Add(new TreeNode(rootLabel));
```

其中 myTreeView 是我们要向其添加节点的 TreeView，rootLabel 是要在 myTreeView 中显示的文本。要向根节点添加子节点，请将新的 TreeNodes 添加到其 Nodes 集合中。我们通过编写以下内容从 TreeView 中选择相应的根节点：

```
myTreeView.Nodes[myIndex]
```

其中 myIndex 是 myTreeView 的 Nodes 集合中根节点的索引。我们通过与向 myTreeView 添加根节点相同的过程向子节点添加节点。要向索引 myIndex 处的根节点添加子节点，请编写

```
myTreeView.Nodes[myIndex].Nodes.Add(new TreeNode(ChildLabel));
```

类 TreeViewDirectoryStructureForm（图 15.28）使用 TreeView 显示用户选择的目录的内容。使用 TextBox 和 Button 来指定目录。首先，输入要显示的目录的完整路径。然后单击 Button 将指定的目录设置为 TreeView 中的根节点。此目录的每个子目录都成为子节点。此布局与 Windows 资源管理器中使用的布局类似。文件夹可以通过单击其左侧出现的加号或减号框来展开或折叠。

```
// Fig. 15.28: TreeViewDirectoryStructureForm.cs
// Using TreeView to display directory structure.
using System;
using System.Windows.Forms;
using System.IO;

namespace TreeViewDirectoryStructure
{
   // Form uses TreeView to display directory structure
   public partial class TreeViewDirectoryStructureForm : Form
   {
      string subdirectory; // store last part of full path name

      // constructor
      public TreeViewDirectoryStructureForm()
      {
         InitializeComponent();
      }

      // populate current node with subdirectories
      public void PopulateTreeView(
         string directoryValue, TreeNode parentNode)
      {
         // array stores all subdirectories in the directory
         string[] directoryArray =
            Directory.GetDirectories(directoryValue);

         // populate current node with subdirectories
         try
         {
            // check to see if any subdirectories are present
            if (directoryArray.Length != 0)
            {
               // for every subdirectory, create new TreeNode,
               // add as a child of current node and recursively
               // populate child nodes with subdirectories
               foreach (string directory in directoryArray)
               {
                  // obtain last part of path name from the full path
                  // name by calling the GetFileNameWithoutExtension
                  // method of class Path
                  subdirectory =
                     Path.GetFileNameWithoutExtension(directory);

                  // create TreeNode for current directory
                  TreeNode myNode = new TreeNode(subdirectory);

                  // add current directory node to parent node
                  parentNode.Nodes.Add(myNode);

                  // recursively populate every subdirectory
                  PopulateTreeView(directory, myNode);
               } // end foreach
            } // end if
            catch (UnauthorizedAccessException)
            {
               parentNode.Nodes.Add("Access denied");
            } // end try
         }
```

```
// handles enterButton click event
private void enterButton_Click(object sender, EventArgs e)
{
   // clear all nodes
   directoryTreeView.Nodes.Clear();

   // check if the directory entered by user exists
   // if it does, then fill in the TreeView,
   // if not, display error MessageBox
   if (Directory.Exists(inputTextBox.Text))
   {
      // add full path name to directoryTreeView
      directoryTreeView.Nodes.Add(inputTextBox.Text);

      // insert subfolders
      PopulateTreeView(
         inputTextBox.Text, directoryTreeView.Nodes[0]);
   } // end if
   else
   {
      MessageBox.Show(inputTextBox.Text + " could not be found.",
          "Directory Not Found", MessageBoxButtons.OK,
          MessageBoxIcon.Error);
   }
}
}
}
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_672_0.png)

### 图 15.28 | 使用 TreeView 显示目录结构。（第 3 部分，共 3 部分。）

当用户单击 enterButton 时，directoryTreeView 中的所有节点都会被清除（第 66 行）。然后，如果目录存在（第 71 行），inputTextBox 中输入的路径将用于创建根节点。第 74 行将目录添加到 directoryTreeView 作为根节点，第 77–78 行调用方法 PopulateTreeView（第 21–60 行），该方法接受一个目录（字符串）和一个父节点。方法 PopulateTreeView 随后创建与其作为参数接收的目录的子目录对应的子节点。

方法 PopulateTreeView（第 21–60 行）使用类 Directory（命名空间 System.IO）的方法 GetDirectories（第 25–26 行）获取子目录列表。方法 GetDirectories 接受一个字符串（当前目录）并返回一个字符串数组（子目录）。如果出于安全原因无法访问目录，则会引发 UnauthorizedAccessException。第 56–59 行捕获此异常并添加一个包含“Access denied”的节点，而不是显示子目录。

如果存在可访问的子目录，第 42–43 行使用类 Path 的方法 GetFileNameWithoutExtension 通过将完整路径缩短为仅目录名来提高可读性。Path 类提供用于处理文件或目录路径字符串的功能。接下来，directoryArray 中的每个字符串都用于创建一个新子节点（第 46 行）。我们使用方法 Add（第 49 行）将每个子节点添加到父节点。然后，对每个子目录递归调用方法 PopulateTreeView（第 52 行），这最终会用整个目录结构填充 TreeView。我们的递归算法在程序加载大型目录时可能会导致延迟。但是，一旦文件夹名称被添加到相应的 Nodes 集合中，就可以无延迟地展开和折叠它们。在下一节中，我们将介绍一种解决此问题的替代算法。

