

- - w = 4
- - x = -17
- - y = -11
- - z = 6

- 5. 将第三个方程修改为与以下方程匹配，然后再次单击“求解”：
  - -2w + x - 2y + 3z = -3

  观察此操作完成大约也需要五秒钟。

- 6. 验证是否显示以下结果：
  - w = -2
  - x = 25
  - y = 7
  - z = -6

- 7. 撤销对第三个方程的更改，使所有方程与步骤 3 中的方程一致，然后单击“求解”。观察此次操作完成所需时间要短得多，因为它使用了之前生成的解。

- 8. 关闭应用程序，然后关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## Lab B：构建泛型类型

### 练习 1：定义泛型接口

### 任务 1：打开 GenericTypes 解决方案

- 1. 以学生身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。
- 3. 从 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，在“语言”下拉列表框中，选择“Visual C#”。
  - c. 单击“添加”。
  - d. 在“代码片段目录”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹，然后单击“选择文件夹”。
  - e. 在“代码片段管理器”对话框中，单击“确定”。
- 4. 打开 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹中的 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2：定义泛型 IBinaryTree 接口

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示的是“用户任务”，在下拉列表框中单击“注释”。
- 2. 在任务列表中，找到“TODO – 定义 IBinaryTree 接口”任务，然后双击该任务。该任务位于 IBinaryTree.cs 文件中。

- 3. 在 BinaryTree 命名空间中，定义一个名为 IBinaryTree 的新泛型公共接口。该接口应采用名为 TItem 的单一类型参数。指定该类型参数必须实现泛型 IComparable 接口。

你的代码应类似于以下代码示例。

```
...
namespace BinaryTree
{
    public interface IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
    }
}
```

- 4. 在 IBinaryTree 接口中，定义以下公共方法：
  - a. Add 方法，采用名为 newItem 的 TItem 对象作为参数，不返回值。
  - b. Remove 方法，采用名为 itemToRemove 的 TItem 对象作为参数，不返回值。
  - c. WalkTree 方法，不采用参数，不返回值。

你的代码应类似于以下代码示例。

```
...
namespace BinaryTree
{
    public interface IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
        void Add(TItem newItem);
        void Remove(TItem itemToRemove);
        void WalkTree();
    }
}
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 练习 2：实现泛型接口

注意：仅在无法完成练习 1 时才执行此任务。如果已成功定义 IBinaryTree 接口，请直接转到任务 2：创建 Tree 类。

### 任务 1：打开 GenericTypes 解决方案

- 打开 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹中的 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2：创建 Tree 类

- 1. 在 BinaryTree 项目中，添加一个名为 Tree 的新类：
  - a. 在“解决方案资源管理器”中，右键单击 BinaryTree 项目，指向“添加”，然后单击“类”。
  - b. 在“添加新项 - BinaryTree”对话框中，在“名称”框中键入 Tree，然后单击“添加”。
- 2. 修改 Tree 类定义。此类应为公共泛型类，采用名为 TItem 的单一类型参数并实现 IBinaryTree 接口。TItem 类型参数必须实现泛型 IComparable 接口。

你的代码应类似于以下代码示例。

```
...
namespace BinaryTree
{
    public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
    }
}
...
```

- 3. 向 Tree 类添加以下自动属性：
  - a. 名为 NodeData 的 TItem 属性。
  - b. 名为 LeftTree 的泛型 Tree<TItem> 属性。
  - c. 名为 RightTree 的泛型 Tree<TItem> 属性。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IBinaryTree<TItem>
where TItem : IComparable<TItem>
{
    public TItem NodeData { get; set; }
    public Tree<TItem> LeftTree { get; set; }
    public Tree<TItem> RightTree { get; set; }
}
```

- 4. 向 Tree 类添加公共构造函数。构造函数应采用名为 nodeValue 的单一 TItem 参数。构造函数应使用 nodeValue 参数初始化 NodeData 成员，然后将 LeftTree 和 RightTree 成员设置为 null。

你的代码应类似于以下代码示例。

```
public Tree(TItem nodeValue)
{
    this.NodeData = nodeValue;
    this.LeftTree = null;
    this.RightTree = null;
}
```

- 5. 在构造函数之后，定义一个名为 Add 的方法。此方法应采用 TItem 对象作为参数，但不返回值。
  你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IBinaryTree<TItem>
where TItem : IComparable<TItem>
{
    ...
    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }

    public void Add(TItem newItem)
    {
    }

    ...
}
```

- 6. 在 Add 方法中，添加代码以将 newItem 对象插入到树的适当位置，执行以下任务：
  - a. 将 newItem 对象的值与 NodeData 属性的值进行比较。两项均实现 IComparable 接口，因此使用 NodeData 属性的 CompareTo 方法。如果两项值相同，CompareTo 方法返回零；如果 NodeData 属性的值大于 newItem 对象的值，则返回正值；如果 NodeData 属性的值小于 newItem 对象的值，则返回负值。
  - b. 如果 newItem 对象的值小于 NodeData 属性的值，执行以下操作将 newItem 对象插入到左子树中：
    - i. 如果 LeftTree 属性为 null，则对其进行初始化，并将 newItem 对象传递给构造函数。
    - ii. 如果 LeftTree 属性不为 null，则递归调用 LeftTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
  - c. 如果 newItem 对象的值大于或等于 NodeData 属性的值，执行以下操作将 newItem 对象插入到右子树中：
    - i. 如果 RightTree 属性为 null，则对其进行初始化，并将 newItem 对象的值传递给构造函数。
    - ii. 如果 RightTree 属性不为 null，则递归调用 RightTree 属性的 Add 方法，并将 newItem 对象作为参数传递。

你的代码应类似于以下代码示例。

```
public void Add(TItem newItem)
{
    TItem currentNodeValue = this.NodeData;

    // Check if the item should be inserted in the left tree.
    // (currentNodeValue.CompareTo(newItem) > 0)
    {
        // Is the left tree null?
        if (this.LeftTree == null)
        {
            this.LeftTree = new Tree<TItem>(newItem);
        }
        else // Call the Add method recursively.
        {
            this.LeftTree.Add(newItem);
        }
    }
    else // Insert in the right tree.
    {
        // Is the right tree null?
        if (this.RightTree == null)
        {
            this.RightTree = new Tree<TItem>(newItem);
        }
        else // Call the Add method recursively.
        {
            this.RightTree.Add(newItem);
        }
    }
}
```

- 7. 在 Add 方法之后，添加另一个名为 WalkTree 的公共方法，该方法不采用任何参数且不返回值。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    ...

    public void Add(TItem newItem)
```

