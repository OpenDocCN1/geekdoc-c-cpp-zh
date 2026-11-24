

您的代码应类似于以下代码示例。

```
private void Populate(Queue<TItem> enumQueue, Tree<TItem> tree)
{
    if (tree.LeftTree != null)
    {
        Populate(enumQueue, tree.LeftTree);
    }

    enumQueue.Enqueue(tree.NodeData);

    if (tree.RightTree != null)
    {
        Populate(enumQueue, tree.RightTree);
    }
}
```

## Task 5: 实现 IEnumerator<T> 和 IEnumerator 方法

- 1. 在类定义中，右键单击 IEnumerator，指向“实现接口”，然后单击“显式实现接口”。

Visual Studio 将为 IEnumerator<T>、IEnumerator 和 IDisposable 接口公开的方法和属性生成存根。

- 2. 找到 Current 属性。

此属性应返回从队列中移除的最后一个 TItem 对象。

- 3. 在 Current 属性的 get 访问器中，使用执行以下操作的代码替换现有代码：

  - a. 如果 enumData 成员为 null，则引发消息为 "Use MoveNext before calling Current" 的新 InvalidOperationException 异常。

  - b. 返回 currentItem 成员的值。

您的代码应类似于以下代码示例。

```
TItem IEnumerator<TItem>.Current
{
    get
    {
        if (this.enumData == null)
        {
            throw new InvalidOperationException("Use MoveNext before calling Current");
        }
        return this.currentItem;
    }
}
```

- 4. 找到 MoveNext 方法。该方法不接受参数，并返回布尔值。

MoveNext 方法应确保初始化内部队列，从内部队列中检索下一项，然后将其存储在 currentItem 属性中。如果操作成功，则该方法返回 true，否则返回 false。

- 5. 在 MoveNext 方法中，使用执行以下操作的代码替换现有代码：

  - a. 如果 enumData 对象为 null，则创建一个新的队列对象，然后调用 Populate 方法，将新的队列对象和 currentData 成员作为参数传递给方法调用。

  - b. 如果 enumData 对象包含任何值，则检索队列中的第一项，将其存储在 currentItem 成员中，然后返回布尔值 true。

  - c. 在方法末尾，返回布尔值 false。

您的代码应类似于以下代码示例。

```
bool System.Collections.IEnumerator.MoveNext()
{
    if (this.enumData == null)
    {
        this.enumData = new Queue<T>();
        Populate(this.enumData, this.currentData);
    }

    if (this.enumData.Count > 0)
    {
        this.currentItem = this.enumData.Dequeue();
        return true;
    }
    return false;
}
```

- 6. 找到 Reset 方法。该方法不接受参数，且不返回值。

此方法应将枚举器重置为其初始状态。为此，请使用 Tree 对象中的数据重新填充内部队列。

- 7. 在 Reset 方法中，使用调用 Populate 方法的代码替换现有代码，将 enumData 和 currentData 成员作为参数传递给该方法。

您的代码应类似于以下代码示例。

```
void System.Collections.IEnumerator.Reset()
{
    Populate(this.enumData, this.currentData);
}
```

- 8. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

## Task 6: 实现 IDisposable 接口

- 1. 在 TreeEnumerator 类中，找到 Dispose 方法。该方法不接受参数且不返回值。

该方法应释放类，放弃任何如果不显式释放可能无法被回收的资源，例如文件流和数据库连接。

> **注意：** Queue 对象不实现 IDisposable 接口，因此您将使用 TreeEnumerator 类的 Dispose 方法来清除队列中的任何数据。

- 2. 在 Dispose 方法中，使用清除 enumQueue 队列对象的代码替换现有代码。

> **提示：** 使用 Queue 类的 Clear 方法来清空 Queue 对象。

您的代码应类似于以下代码示例。

```
void IDisposable.Dispose()
{
    this.enumData.Clear();
}
```

- 3. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

## Task 7: 修改 Tree 类以返回 TreeEnumerator 对象

- 1. 在任务列表中，找到“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务，然后双击此任务。

此任务位于 Tree 类中。

  - a. 如果任务列表尚未可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，则在下拉列表框中单击“注释”。
  - c. 双击“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务。

- 2. 删除注释。在 GetEnumerator 方法中，使用创建并初始化新 TreeEnumerator 对象的代码替换现有代码。将 TItem 类型指定为类型参数，并将 current 作为参数传递给 TreeEnumerator 构造函数。返回创建的 TreeEnumerator 对象。

您的代码应类似于以下代码示例。

```
public IEnumerator<TItem> GetEnumerator()
{
    return new TreeEnumerator<TItem>(this);
}
```

- 3. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

## Task 8: 使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。

BinaryTreeTestHarness 项目的此版本包含与练习 1 中相同的代码并执行相同的测试。但是，它已更新以测试您刚刚添加的枚举器功能：

  - 在“解决方案资源管理器”中，在 BinaryTreeTestHarness 项目中，双击 Program.cs。

- 2. 检查 TestIteratorsIntegers 方法。

此方法使用与练习 1 中相同的迭代器树来测试您刚刚实现的迭代器功能。该方法通过调用 CreateTreeOfIntegers 方法构建树，然后使用 foreach 语句遍历列表并将每个值打印到控制台。然后，该方法尝试按逆序遍历树，并将每个项打印到控制台。

**注意：** 您将在下一个练习中添加启用树逆向迭代的功能。预计尝试逆转树时会引发 NotImplementedException 异常。TestIteratorsIntegers 方法将在发生此情况时捕获该异常，并向控制台打印一条消息。

- 3. 检查 TestIteratorsStrings 方法。

此方法使用与 TestIteratorsIntegers 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能，但它使用与您在练习 1 中使用的相同的基于字符串的树。该方法使用 CreateTreeOfStrings 方法构建树，遍历树，然后将所有项打印到控制台。此方法还尝试按逆序显示树中的数据，并将遇到 NotImplementedException 异常（您将在下一个练习中实现此功能）。

- 4. 检查 TestIteratorsTestResults 方法。

此方法使用与 TestIteratorsIntegers 和 TestIteratorsStrings 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能。它通过调用 CreateTreeOfTestResults 方法（如练习 1 中所示）使用基于 TestResult 的树。

- 5. 运行 BinaryTreeTestHarness 应用程序：

  - 在“调试”菜单上，单击“启动但不调试”。

- 6. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
-8
8
0
5
5
10
10
11
14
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

- 7. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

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
10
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
```

