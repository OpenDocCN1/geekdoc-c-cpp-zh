

- 7. 检查 TestDeleteRootNodeTestResult 方法。
  该方法使用与 TestDeleteRootNodeInteger 和 TestDeleteRootNodeString 方法类似的逻辑来测试 Remove 方法功能，使用与 TestTestResultTree 方法相同的基于 TestResult 的树。在此测试中，Deflection 值为 190 的 TestResult 对象被删除两次以测试根节点删除。

- 8. 运行 BinaryTreeTestHarness 应用程序：
  - 在“调试”菜单上，单击“不启动调试”。

- 9. 验证控制台窗口中的输出与以下代码示例类似。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
10
11
14
15
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

- 请注意：
  - a. 控制台显示 TestIntegerTree 方法的输出。
  - b. 树由 WalkTree 方法按数值顺序显示。
  - c. 最初，列表包含 10 个项目，然后在调用 Remove 方法后，树包含九个项目。
  - d. Remove 方法删除值 11，因此 Contains 方法的结果为 false。还请注意，Contains 方法验证值 -12 的存在。
  - e. IndexOf 方法报告值 5 在列表中的位置为 3。通过检索位置 3 的值来确认，该值显示为 5。

- 10. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例类似。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
11
14
15

Remove 10 twice

After
-12
-8
0
5
5
11
14
15
```

请注意，树在第一个列表中显示两个值为 10 的实例。然后，在删除这些值后，列表不再包含它们。还请注意，在删除根节点值后，树保留剩余值并继续按预期工作。

- 11. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Count: 10
Remove: ("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此测试与您在步骤 9 中执行的测试相同，但使用字符串数据执行。列表中的项目按字母顺序显示。

- 12. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
p936
r483
z837
```

- 13. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 200, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此测试与您在步骤 9 和 11 中执行的测试相同，但此测试基于 TestResult 对象。项目按 Deflection 属性的值以数值顺序显示。

- 14. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

删除 def190 两次

```
After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

- 15. 按两次 ENTER 以返回到 Visual Studio。

## 练习 2：通过编写代码实现枚举器

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex2\Starter 文件夹中打开 CustomCollections 解决方案。

注意：Ex2 文件夹中的 CustomCollections 解决方案在功能上与您在练习 1 中完成的代码相同。但是，它包含更新的任务列表和更新的测试 harness，以使您能够完成此练习。

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 13\Ex2\Starter 文件夹，单击 CustomCollections.sln，然后单击“打开”。

### 任务 2：创建 TreeEnumerator 类

在 BinaryTree 项目中，添加一个名为 TreeEnumerator 的新类。此类应实现 IEnumerator 接口，并应采用类型参数 TItem，其中 TItem 类型实现 IComparable 接口。

- a. 在解决方案资源管理器中，右键单击 BinaryTree 项目，指向“添加”，然后单击“类”。
- b. 在“添加新项 - BinaryTree”对话框中，在名称框中键入 TreeEnumerator，然后单击“添加”。
- c. 在 TreeEnumerator.cs 文件中，修改 TreeEnumerator 类定义以使类为泛型，基于名为 TItem 的类型参数。指定该类实现 IEnumerator<TItem> 泛型接口，且 TItem 类型参数实现 IComparable<TItem> 泛型接口。

您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
{
    where TItem : IComparable<TItem>
}
```

### 任务 3：添加类级变量和构造函数

- 1. 在 TreeEnumerator 类中，添加以下成员：

  - a. 名为 currentData 的 Tree<TItem> 对象，初始化为 null 值。
  - b. 名为 currentItem 的 TItem 对象，初始化为默认 TItem 对象。
  - c. 名为 enumData 的私有 Queue<TItem> 对象，初始化为 null 值。

此成员持有枚举器将要迭代的项目的内部队列。您将使用 Tree 对象中的项目填充此队列。

您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
    where TItem : IComparable<TItem>
{
    private Tree<TItem> currentData = null;
    private TItem currentItem = default(TItem);
    private Queue<TItem> enumData = null;
}
```

- 2. 添加一个构造函数。构造函数应接受名为 data 的 Tree<TItem> 参数，并应使用此参数的值初始化 currentData 成员。
  您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
    where TItem : IComparable<TItem>
{
    ...
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
    }
}
```

### 任务 4：添加用于填充队列的方法

- 在构造函数下方，添加一个名为 Populate 的新私有方法。该方法应接受名为 enumQueue 的 Queue<TItem> 参数和名为 tree 的 Tree<TItem> 参数。它不应返回值。向该方法添加代码以执行以下操作：

  - a. 如果 tree 参数的 LeftTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.LeftTree 属性作为参数传递给该方法。
  - b. 将 tree 参数的 tree.NodeData 属性值添加到 enumQueue 队列。
  - c. 如果 tree 参数的 RightTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.RightTree 属性作为参数传递给该方法。

此代码遍历树，并按顺序将找到的每个项目填充到队列中。

