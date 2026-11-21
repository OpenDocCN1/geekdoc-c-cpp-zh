

```csharp
public int CompareTo(object obj)
{
    Circle circObj = (Circle)obj; // cast the parameter to its real type
    if (this.Area == circObj.Area())
        return 0;

    if (this.Area() > circObj.Area())
        return 1;

    return -1;
}
```

如果你检查 System.IComparable 接口，你会发现其参数定义为 object。然而，这种方法不是类型安全的。要理解为什么会这样，请考虑如果你尝试将不是 Circle 的对象传递给 CompareTo 方法会发生什么。System.IComparable 接口要求使用强制类型转换才能访问 Area 方法。如果参数不是 Circle 而是其他类型的对象，此强制类型转换将失败。但是，System 命名空间还定义了泛型 IComparable<T> 接口，其中包含以下方法：

```csharp
int CompareTo(T other);
```

请注意，此方法采用类型参数（T）而不是 object，因此比接口的非泛型版本安全得多。以下代码演示了如何在 Circle 类中实现此接口：

```csharp
class Circle : System.IComparable<Circle>
{
    ...
    public int CompareTo(Circle other)
    {
        if (this.Area == other.Area())
            return 0;

        if (this.Area() > other.Area())
            return 1;

        return -1;
    }
}
```

CompareTo 方法的参数必须与接口中指定的类型（IComparable<Circle>）匹配。通常，最好实现 System.IComparable<T> 接口，而不是 System.IComparable 接口。你也可以同时实现两者，就像 .NET Framework 中的许多类型所做的那样。

## 创建 Tree<TItem> 类

- 1. 如果 Visual Studio 2010 未运行，请启动它。

- 2. 如果你使用的是 Microsoft Visual Studio 2010 Standard 或 Visual Studio 2010 Professional，请执行以下任务以创建新的类库项目：

  - 2.1. 在“文件”菜单上，指向“新建”，然后单击“项目”。

  - 2.2. 在“新建项目”对话框中，在中间窗格中选择“类库”模板。

  - 2.3. 在“名称”文本框中，键入 BinaryTree。

  - 2.4. 在“位置”文本框中，在“文档”文件夹下指定 \Microsoft Press\Visual CSharp Step By Step\Chapter 18。

  - 2.5. 单击“确定”。

- 3. 如果你使用的是 Microsoft Visual C# 2010 Express，请执行以下任务以创建新的类库项目：

  - 3.1. 在“工具”菜单上，单击“选项”。

  - 3.2. 在“选项”对话框中，选择“显示所有设置”复选框。

  - 3.3. 在左窗格的树视图中，单击“项目和解决方案”。

  - 3.4. 在右窗格中，在“Visual Studio 项目位置”文本框中，将位置指定为“文档”文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 18 文件夹。

  - 3.5. 单击“确定”。

  - 3.6. 在“文件”菜单上，单击“新建项目”。

  - 3.7. 在“新建项目”对话框中，单击“类库”图标。

  - 3.8. 在“名称”字段中，键入 BinaryTree。

  - 3.9. 单击“确定”。

- 4. 在“解决方案资源管理器”中，右键单击 Class1.cs，单击“重命名”，并将文件名更改为 Tree.cs。出现提示时，允许 Visual Studio 同时更改类名和文件名。

- 5. 在“代码和文本编辑器”窗口中，将 Tree 类的定义更改为 Tree<TItem>，如以下代码中粗体所示：

```csharp
public class Tree<TItem>
{
}
```

- 6. 在“代码和文本编辑器”窗口中，按以下粗体所示修改 Tree<TItem> 类的定义，以指定类型参数 TItem 必须表示实现泛型 IComparable<TItem> 接口的类型。

修改后的 Tree<TItem> 类定义应如下所示：

```csharp
public class Tree<TItem> where TItem : IComparable<TItem>
{
}
```

- 7. 向 Tree<TItem> 类添加三个公共自动属性：一个名为 NodeData 的 TItem 属性和两个名为 LeftTree 和 RightTree 的 Tree<TItem> 属性，如以下粗体所示：

```csharp
public class Tree<TItem> where TItem : IComparable<TItem>
{
    public TItem NodeData { get; set; }
    public Tree<TItem> LeftTree { get; set; }
    public Tree<TItem> RightTree { get; set; }
}
```

- 8. 向 Tree<TItem> 类添加一个构造函数，该构造函数接受一个名为 nodeValue 的 TItem 参数。在构造函数中，将 NodeData 属性设置为 nodeValue，并将 LeftTree 和 RightTree 属性初始化为 null，如以下代码中粗体所示：

```csharp
public class Tree<TItem> where TItem : IComparable<TItem>
{
    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }
    ...
}
```

> 注意 请注意，构造函数的名称不包含类型参数；它称为 Tree，而不是 Tree<TItem>。

- 9. 向 Tree<TItem> 类添加一个名为 Insert 的公共方法，如以下代码中粗体所示。此方法将 TItem 值插入树中。

方法定义应如下所示：

```csharp
public class Tree<TItem> where TItem : IComparable<TItem>
{
    ...
    public void Insert(TItem newItem)
    {
    }
    ...
}
```

Insert 方法实现了前面描述的用于创建有序二叉树的递归算法。程序员将使用构造函数创建树的初始节点（没有默认构造函数），因此 Insert 方法可以假设树不为空。下面重现了检查树是否为空之后的算法部分，以帮助你理解在以下步骤中为 Insert 方法编写的代码：

```
...
Examine the value of the node, N, of the tree, T
If the value of N is greater than that of the new item, I
Then
If the left subtree of T is empty
Then
Construct a new left subtree of T with the item I as the node, and empty
left and right subtrees
Else
Insert I into the left subtree of T
End If
...
```

- 10. 在 Insert 方法中，添加一条语句来声明类型为 TItem 的局部变量 currentNodeValue。将此变量初始化为树的 NodeData 属性的值，如下所示：

```csharp
public void Insert(TItem newItem)
{
    TItem currentNodeValue = this.NodeData;
}
```

- 11. 在 currentNodeValue 变量定义之后，将以下粗体所示的 if-else 语句添加到 Insert 方法中。此语句使用 IComparable<T> 接口的 CompareTo 方法来确定当前节点的值是否大于新项：

```csharp
public void Insert(TItem newItem)
{
    TItem currentNodeValue = this.NodeData;
    if (currentNodeValue.CompareTo(newItem) > 0)
    {
    } // Insert the new item into the left subtree
    else
    {
    } // Insert the new item into the right subtree
}
```

- 12. 使用以下代码块替换 // Insert the new item into the left subtree 注释：

```csharp
if (this.LeftTree == null)
{
    this.LeftTree = new Tree<TItem>(newItem);
}
else
{
    this.LeftTree.Insert(newItem);
}
```

这些语句检查左子树是否为空。如果是，则使用新项创建一棵新树，并将其作为当前节点的左子树附加；否则，通过递归调用 Insert 方法将新项插入现有的左子树中。

- 13. 使用将新节点插入右子树的等效代码替换 // Insert the new item into the right subtree 注释：

```csharp
if (this.RightTree == null)
{
    this.RightTree = new Tree<TItem>(newItem);
}
else
{
    this.RightTree.Insert(newItem);
}
```

- 14. 在 Insert 方法之后，向 Tree<TItem> 类添加另一个名为 WalkTree 的公共方法。此方法遍历树，按顺序访问每个节点并打印其值。

方法定义应如下所示：

```csharp
public void WalkTree()
{
}
```

- 15. 将以下语句添加到 WalkTree 方法中。这些语句实现了前面描述的用于打印二叉树内容的算法：

```csharp
if (this.LeftTree != null)
{
    this.LeftTree.WalkTree();
}
Console.WriteLine(this.NodeData.ToString());
if (this.RightTree != null)
{
    this.RightTree.WalkTree();
}
```

