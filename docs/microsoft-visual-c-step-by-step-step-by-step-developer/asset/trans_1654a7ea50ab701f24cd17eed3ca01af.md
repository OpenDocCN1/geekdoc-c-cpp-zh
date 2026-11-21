
## System.IComparable 和 System.IComparable<T> 接口

将节点插入二叉树的算法要求你将要插入的节点的值与树中已有的节点进行比较。如果你使用的是数值类型，例如 int，可以使用 <、> 和 == 运算符。但是，如果你使用的是其他类型，例如前面章节中描述的 Mammal 或 Circle，该如何比较对象呢？

如果你需要创建一个类，该类需要能够按照某种自然（或可能不自然）的顺序比较值，则应实现 IComparable 接口。该接口包含一个名为 CompareTo 的方法，该方法接受一个指定要与当前实例进行比较的对象的参数，并返回一个指示比较结果的整数，如下表所示：

| 值 | 含义 |
| --- | --- |
| 小于 0 | 当前实例小于参数的值。 |
| 0 | 当前实例等于参数的值。 |
| 大于 0 | 当前实例大于参数的值。 |

例如，请考虑第 7 章中描述的 Circle 类。让我们在此再次查看它：

```
class Circle
{
    public Circle(int initialRadius)
    {
        radius = initialRadius;
    }

    public double Area()
    {
        return Math.PI * radius * radius;
    }

    private double radius;
}
```

通过实现 System.IComparable 接口并提供 CompareTo 方法，可以使 Circle 类成为“可比较”的。在此示例中，CompareTo 方法根据 Circle 对象的面积进行比较。面积较大的 Circle 被视为大于面积较小的 Circle。

```
class Circle : System.IComparable
{
    ...

    public int CompareTo(object obj)
    {
        Circle cirObj = (Circle)obj; // cast the parameter to its real type
        if (this.Area() == cirObj.Area())
            return 0;
        if (this.Area() > cirObj.Area())
            return 1;
        return -1;
    }
}
```

如果你检查 System.IComparable 接口，会发现其参数定义为 object。但是，这种方法不是类型安全的。要理解原因，请考虑如果尝试将不是 Circle 对象的内容传递给 CompareTo 方法会发生什么。System.IComparable 接口要求使用强制转换来访问 Area 方法。如果参数不是 Circle 而是其他类型的对象，此强制转换将失败。但是，System 命名空间还定义了泛型 IComparable<T> 接口，该接口包含以下方法：

```
int CompareTo(T other);
```

请注意，此方法采用类型参数 (T) 而不是 object，因此比该接口的非泛型版本安全得多。以下代码演示了如何在 Circle 类中实现此接口：

```
class Circle : System.IComparable<Circle>
{
    ...

    public int CompareTo(Circle other)
    {
        if (this.Area() == other.Area())
            return 0;
        if (this.Area() > other.Area())
            return 1;
        return -1;
    }
}
```

CompareTo 方法的参数必须与接口 IComparable<Circle> 中指定的类型匹配。通常，最好实现 System.IComparable<T> 接口，而不是 System.IComparable 接口。你也可以同时实现两者，.NET 中的许多类型都是这样做的。

## 创建 Tree<TItem> 类

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。
- 2. 在“文件”菜单上，指向“新建”，然后选择“项目”。
- 3. 在“创建新项目”对话框中，将“语言”下拉列表框设置为 C#，将“平台”下拉列表框设置为 Windows，将“项目类型”下拉列表框设置为“所有项目类型”。选择“类库”模板，然后选择“下一步”：

![](img/9e8943a8ec32fe260d556824a524bdf0_453_0.png)

- 4. 在“配置新项目”对话框中，在“项目名称”框中键入 BinaryTree。在“位置”框中，指定你的“文档”文件夹中的 \Microsoft Press\VCSBS\Chapter 17。然后选择“下一步”。
- 5. 在“其他信息”对话框中，将框架设置为 .NET 6.0，然后选择“创建”。

使用“类库”模板，可以创建可被不同应用程序重用的程序集。若要在应用程序中使用类库中的类，必须先将包含类库已编译代码的程序集复制到计算机上（如果你不是自己创建的），然后添加对该程序集的引用。

- 6. 在“解决方案资源管理器”中，右键单击 Class1.cs，选择“重命名”，并将文件名更改为 Tree.cs。出现提示时，允许 Visual Studio 同时更改类名和文件名。
- 7. 在“代码和文本编辑器”窗口中，将 Tree 类的定义更改为 Tree<TItem>，如以下代码中加粗所示：

```
public class Tree<TItem>
{
}
```

- 8. 在“代码和文本编辑器”窗口中，修改 Tree<TItem> 类的定义，以指定类型参数 TItem 必须表示实现泛型 IComparable<TItem> 接口的类型。修改后的 Tree<TItem> 类定义应如下所示（更改内容已加粗）：

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
}
```

- 9. 向 Tree<TItem> 类添加三个公共自动属性：一个名为 NodeData 的 TItem 属性，以及名为 LeftTree 和 RightTree 的 Tree<TItem> 属性，如以下代码示例中加粗所示。请注意，LeftTree 和 RightTree 属性均显式声明为可为 null 的类型。

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
    public TItem NodeData { get; set; }
    public Tree<TItem>? LeftTree { get; set; }
    public Tree<TItem>? RightTree { get; set; }
}
```

- 10. 向 Tree<TItem> 类添加一个构造函数，该构造函数接受一个名为 nodeValue 的 TItem 参数。在构造函数中，将 NodeData 属性设置为 nodeValue，并将 LeftTree 和 RightTree 属性初始化为 null，如以下代码中加粗所示：

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
    ...
    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }
}
```

> 注意 构造函数的名称不包含类型参数；它称为 Tree，而不是 Tree<TItem>。

- 11. 向 Tree<TItem> 类添加一个名为 Insert 的公共方法，如以下代码中加粗所示。此方法将向树中插入一个 TItem 值（完成后）。方法定义应如下所示：

```
public class Tree<TItem> where TItem: IComparable<TItem>
{
 ...
 public void Insert(TItem newItem)
 {
 }
}
```

你将实现前面描述的用于创建有序二叉树的递归算法。构造函数创建树的初始节点，因此 Insert 方法可以假设树不为空。以下代码是检查树是否为空后运行的算法部分。此处重现此代码，以帮助你理解在以下步骤中要为 Insert 方法编写的代码：

```
...
Examine the value of the node, N, of the tree, B
If the value of N is greater than that of the new item, I
Then
 If the left subtree of B is empty
 Then
 Construct a new left subtree of B with the item I as the node, and empty
 left and right subtrees
 Else
 Insert I into the left subtree of B
 End If
...
```

- 12. 在 Insert 方法中，添加一条语句来声明类型为 TItem、名为 currentNodeValue 的局部变量。将此变量初始化为树的 NodeData 属性的值，如以下示例中加粗所示：

```
public void Insert(TItem newItem)
{
 TItem currentNodeValue = this.NodeData;
}
```

- 13. 将以下代码中加粗的 if...else 语句添加到 Insert 方法中，位置在 currentNodeValue 变量定义之后。此语句使用 IComparable<T> 接口的 CompareTo 方法来确定当前节点的值是否大于新项的值：

```
public void Insert(TItem newItem)
{
 TItem currentNodeValue = this.NodeData;
 if (currentNodeValue.CompareTo(newItem) > 0)
 {
 // Insert the new item into the left subtree
 }
 else
{
```
