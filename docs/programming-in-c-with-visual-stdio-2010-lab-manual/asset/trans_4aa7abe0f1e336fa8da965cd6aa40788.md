

- 3. 将 TestHarness 项目设置为启动项目：
  - 在“解决方案资源管理器”中，右键单击 TestHarness，然后单击“设置为启动项目”

## Task 3: 完成测试 harness

- 1. 打开 Program.cs 文件：
  - 在“解决方案资源管理器”的 TestHarness 项目中，双击 Program.cs。

- 2. 在 Main 方法中，添加代码以实例化一个名为 tree 的新 IBinaryTree 对象，使用 int 作为类型参数。将值 5 传递给构造函数。此代码创建一个新的整数二叉树，并添加一个包含值 5 的初始节点。
  - 你的代码应类似于以下代码示例。

```
...
static void Main(string[] args)
{
    IBinaryTree<int> tree = new Tree<int>(5);
    tree.Add(1);
    tree.Add(4);
    tree.Add(7);
    tree.Add(3);
    tree.Add(4);
}
...
```

- 3. 向 Main 方法添加代码，以按以下顺序将以下值添加到树中：
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
  - 你的代码应类似于以下代码示例。

- 4. 向 Main 方法添加代码，以执行以下操作：
  - a. 将消息 "Current Tree: " 打印到控制台，然后对 tree 对象调用 WalkTree 方法。
  - b. 将消息 "Add 15" 打印到控制台，然后将值 15 添加到树中。
  - c. 将消息 "Current Tree: " 打印到控制台，然后对 tree 对象调用 WalkTree 方法。
  - d. 将消息 "Remove 5" 打印到控制台，然后从树中移除值 5。
  - e. 将消息 "Current Tree: " 打印到控制台，然后对 tree 对象调用 WalkTree 方法。
  - f. 在方法末尾暂停，直到按下 ENTER 键。

  你的代码应类似于以下代码示例。

```
static void Main(string[] args)
{
...
Console.WriteLine("Current Tree: ");
tree.WalkTree();
Console.WriteLine("Add 15");
tree.Add(15);
Console.WriteLine("Current Tree: ");
tree.WalkTree();
Console.WriteLine("Remove 5");
tree.Remove(5);
Console.WriteLine("Current Tree: ");
tree.WalkTree();
Console.ReadLine();
}
...
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## Task 4: 测试 BinaryTree 项目

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动不调试”

- 2. 验证控制台窗口中的输出是否类似于以下代码示例。请注意，二叉树中的数据已排序，并以升序显示。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 3. 按 ENTER 键关闭控制台窗口，然后返回到 Visual Studio。

## Exercise 4: 实现泛型方法

### Task 1: 打开 GenericTypes 解决方案

- 在 E:\Labfiles\Lab 12\Lab B\Ex4\Starter 文件夹中打开 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex4\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

注意：Ex4 文件夹中的 GenericTypes 解决方案在功能上与你在练习 3 中完成的代码相同。但是，它包含一个更新的任务列表和一个新的测试项目，以使你能够完成此练习。

### Task 2: 创建 BuildTree 方法

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 添加 BuildTree 泛型方法”任务，然后双击此任务。此任务位于 Tree 类的末尾。

- 3. 删除“TODO - 添加 BuildTree 泛型方法”注释，然后向 Tree 类添加一个名为 BuildTree 的公共静态泛型方法。该方法的类型参数应称为 TreeItem，并且该方法应返回一个泛型 Tree<TreeItem> 对象。TreeItem 类型参数必须表示实现泛型 IComparable<TreeItem> 接口的类型。该方法应采用两个参数：一个名为 nodeValue 的 TreeItem 对象和一个名为 values 的 TreeItem 对象的 params 数组。你的代码应类似于以下示例。

```
public static Tree<TreeItem> BuildTree<TreeItem>
(TreeItem nodeValue, params TreeItem[] values)
where TreeItem : IComparable<TreeItem>
{
}
```

- 4. 在 BuildTree 方法中，添加代码以使用作为参数传入的数据构造一个新 Tree 对象，方法是执行以下操作：
  - a. 使用 TreeItem 类型参数定义一个名为 tree 的新 Tree 对象，并使用 nodeValue 参数初始化新 Tree 对象。
  - b. 遍历 **values** 数组，并将数组中的每个值添加到 **tree** 对象。
  - c. 在方法末尾返回 **tree** 对象。

你的代码应类似于以下代码示例。

```
public static Tree<TreeItem> BuildTree<TreeItem>
(TreeItem nodeValue, params TreeItem[] values)
where TreeItem : IComparable<TreeItem>
{
    Tree<TreeItem> tree = new Tree<TreeItem>(nodeValue);
    foreach (TreeItem item in values)
    {
        tree.Add(item);
    }
    return tree;
}
```

### Task 3: 修改测试 harness 以使用 BuildTree 方法

- 1. 在任务列表中，找到“TODO - 修改测试 harness 以使用 BuildTree 方法”任务，然后双击此任务。

此任务位于 TestHarness 项目的 Program.cs 类文件的 **Main** 方法中。

- 2. 在 **Main** 方法中，删除实例化 **tree** 对象并向树中添加前五个值的现有代码。将此代码替换为调用 **BuildTree** 方法的语句，以基于整数类型创建一个名为 **tree** 的新 **Tree** 对象，并使用以下整数值：
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
  - f. 5

你的代码应类似于以下代码示例。

```
static void Main(string[] args)
{
    IBinaryTree<int> tree =
    Tree<int>.BuildTree<int>(1, new int[]{4, 7, 3, 4, 5});
    Console.WriteLine("Current Tree: ");
    ...
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序：
  - 在“调试”菜单上，单击“启动不调试”。

- 5. 验证控制台窗口中的输出是否类似于以下代码示例。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 6. 按 ENTER 键关闭控制台窗口。

- 7. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## Module 13

## Lab Answer Key: Building and Enumerating Custom Collection Classes

目录：

- 练习 1: 实现 IList<TItem> 接口 2
- 练习 2: 通过编写代码实现枚举器 19
- 练习 3: 通过使用迭代器实现枚举器 32

## Lab 13: 生成和枚举自定义集合类

### Exercise 1: 实现 IList<TItem> 接口

#### Task 1: 打开 CustomCollections 解决方案

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

- 3. 在 E:\Labfiles\Lab 13\Ex1\Starter 文件夹中打开 CustomCollections 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 13\Ex1\Starter 文件夹，单击 CustomCollections.sln，然后单击“打开”。

#### Task 2: 修改 Tree 类以实现 IList<TItem> 接口

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 实现泛型 IList<TItem> 接口”任务，然后双击此任务。此任务位于 Tree 类中。

- 3. 删除“TODO - 实现泛型 IList<TItem> 接口”注释，然后修改类定义以实现泛型 IList 接口。将 TItem 指定为类型参数（这是 Tree 类引用的类型参数）。你的代码应类似于以下代码示例。

