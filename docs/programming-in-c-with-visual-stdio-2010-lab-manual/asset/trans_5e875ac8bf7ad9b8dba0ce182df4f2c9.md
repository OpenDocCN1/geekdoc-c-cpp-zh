

- 4. 将 get 访问器中的代码替换为执行以下操作的代码：
  - a. 如果 index 参数的值小于零，或大于 Count 属性的值，则引发带有以下参数的 ArgumentOutOfRangeException 异常：
    - i. 字符串值 "index"。
    - ii. index 参数的值。
    - iii. 字符串值 "Indexer out of range"。
  - b. 在 get 访问器的末尾，调用 GetItemAtIndex 方法。将 index 变量的值传递给 GetItemAtIndex 方法。返回通过调用 GetItemAtIndex 方法检索到的项的 NodeData 属性的值。

你的代码应类似于以下代码示例。

```
public TItem this[int index]
{
    get
    {
        if (index < 0 || index >= Count)
        {
            throw new ArgumentOutOfRangeException
                ("index", index, "Indexer out of range");
        }

        return GetItemAtIndex(index).NodeData;
    }
    set
    {
        throw new NotImplementedException();
    }
}
```

- 5. 找到 Clear 方法。该方法不接受任何参数，也不返回值。

此方法应清除树的内容并将其返回到默认状态。当前，该方法引发 NotImplementedException 异常。

- 6. 将 Clear 方法中的代码替换为执行以下操作的代码：
  - a. 将 LeftTree 属性设置为 null。
  - b. 将 RightTree 属性设置为 null。
  - c. 将 NodeData 属性设置为 TItem 对象的默认值。

你的代码应类似于以下代码示例：

```
public void Clear()
{
    LeftTree = null;
    RightTree = null;
    NodeData = default(TItem);
}
```

- 7. 找到 Contains 方法。该方法接受 TItem 参数 item，并返回布尔值。

此方法应遍历树并返回一个布尔值，该值指示与 item 参数的值匹配的节点是否存在于树中。当前，该方法引发 NotImplementedException 异常。

- 8. 将 Contains 方法中的代码替换为执行以下操作的代码：
  - a. 如果 NodeData 属性的值与 item 参数的值相同，则返回 true。
  - b. 如果 NodeData 属性的值大于 item 参数的值，且 LeftTree 属性不为 null，则返回对 LeftTree.Contains 方法的递归调用的结果，将 item 参数传递给 Contains 方法。
  - c. 如果 NodeData 属性的值小于 item 参数的值，且 RightTree 属性不为 null，则返回对 RightTree.Contains 方法的递归调用的结果，将 item 参数传递给 Contains 方法。
  - d. 在方法末尾，返回 false。

你的代码应类似于以下代码示例。

```
public bool Contains(TItem item)
{
    if (NodeData.CompareTo(item) == 0)
    {
        return true;
    }

    if (NodeData.CompareTo(item) > 0)
    {
        if (this.LeftTree != null)
            return this.LeftTree.Contains(item);
    }
    else
    {
        if (this.RightTree != null)
            return this.RightTree.Contains(item);
    }
    return false;
}
```

- 9. 找到 Count 属性。

此属性是只读的，并应返回一个表示树中项总数的整数。当前，get 访问器引发 NotImplementedException 异常。

- 10. 将 get 访问器中的代码替换为调用 GetCount 方法的代码，向方法调用传递 0。返回 GetCount 方法计算的值。

你的代码应类似于以下代码示例。

```
public int Count
{
    get
    {
        return this.GetCount(0);
    }
}
```

- 11. 找到 IsReadOnly 属性。

此属性应返回一个布尔值，该值指示树是否为只读。

- 12. 将 get 访问器中的代码替换为返回布尔值 false 的语句。

你的代码应类似于以下代码示例。

```
public bool IsReadOnly
{
    get
    {
        return false;
    }
}
```

- 13. 找到 ICollection<TItem>.Remove 方法。该方法接受名为 item 的 TItem 参数，并返回布尔值。

此方法应检查与 item 参数的值匹配的节点是否存在于树中，如果存在，则从树中删除该项。如果移除了某项，则该方法应返回 true；否则，该方法应返回 false。

> **注意：** 此 Remove 方法的版本使用接口名称进行完全限定。这是为了将其与 Tree 类中其他位置定义的本地 Remove 方法区分开来。

- 14. 在 ICollection<TItem>.Remove 方法中，用执行以下操作的语句替换现有代码：
  - a. 如果树包含与 item 参数中的值匹配的节点，则调用本地 Remove 方法，然后返回 true。
  - b. 在方法末尾，返回 false。

你的代码应类似于以下代码示例。

```
bool ICollection<TItem>.Remove(TItem item)
{
    if (this.Contains(item) == true)
    {
        this.Remove(item);
        return true;
    }
    return false;
}
```

- 15. 生成解决方案并更正任何错误：
  - • 在“生成”菜单上，单击“生成解决方案”。

## Task 5: 使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件并检查 Main 方法。
  - • 在解决方案资源管理器中，在 BinaryTreeTestHarness 项目中，双击 Program.cs。

BinaryTreeTestHarness 项目包含你将用于测试已完成 BinaryTree 类的代码。你将在后续练习中继续扩展 BinaryTree 类，因此 BinaryTree 类当前尚未完成。出于此原因，此练习不使用测试工具中的一些方法。

Main 方法包含对你即将检查的每个测试方法的方法调用：

- 2. 检查 TestIntegerTree 方法。

TestIntegerTree 方法测试 BinaryTree 类的 Remove 和 Contains 方法以及索引器功能。首先，该方法调用 CreateATreeOfIntegers 方法来生成包含 10 个值的示例树。然后，该方法调用 WalkTree 方法，该方法按数值顺序将每个节点值打印到控制台。

> **注意：** CreateATreeOfIntegers 方法创建一个包含值 10、5、11、5、–12、15、0、14、–8 和 10 的 Tree 对象，这些值按方法添加它们的顺序排列。

然后，该方法调用 Count 方法并将结果打印到控制台。该方法将树转换为 ICollection 对象，然后调用 Remove 方法从树中移除值 11。该方法再次将 Count 方法的结果打印到控制台，以证明已移除某项。

> **注意：** BinaryTree 类包含两个 Remove 方法，在这种情况下，测试方法应调用接口定义的 ICollection.Remove 方法。为了使测试方法能够执行此操作，它必须将 Tree 对象转换为 ICollection 对象。

然后，该方法通过使用值 11（刚刚移除）和 –12（已知存在于列表中）调用 Contains 方法来测试 Contains 方法。

最后，该方法通过先检索树中值 5 的索引并将索引打印到控制台，然后使用相同的索引从树中的该位置检索值 5 来测试树索引器。

- 3. 检查 TestDeleteRootNodeInteger 方法。

TestDeleteRootNodeInteger 方法测试 Remove 方法在尝试移除树根节点时的功能。当从树中移除根节点值时，下一个可用节点应被复制到其位置，以使树能够继续正常工作。

在此测试中，根节点的值为 10。存在第二个值为 10 的节点，因此必须调用 Remove 方法两次来移除这两个值。

该方法首先调用 CreateTreeOfIntegers 方法来生成示例树，然后通过调用 WalkTree 方法将树打印到控制台。然后，该方法将 Tree 对象转换为 ICollection 对象，并调用 Remove 方法两次来移除两个值为 10 的节点。最后，该方法再次调用 WalkTree 方法以验证树仍能正确运行。

- 4. 检查 TestStringTree 方法。

此方法使用与 TestIntegerTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能。此方法使用包含字符串值“k203”、“p624”、“p936”、“h624”、“a279”、“z837”、“e762”、“r483”、“d776”和“k203”的 BinaryTree 对象。在此测试中，Remove 方法使用“p936”字符串值进行测试，索引器使用“h624”字符串值进行测试。

- 5. 检查 TestDeleteRootNodeString 方法。

此方法使用与 TestDeleteRootNodeInteger 方法类似的逻辑来测试 Remove 方法功能，使用与 TestStringTree 方法相同的基于字符串的树。在此测试中，“k203”字符串值被移除两次以测试根节点移除。

- 6. 检查 TestResultTree 方法。

此方法使用与 TestIntegerTree 和 TestStringTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能，但它使用基于 TestResult 类型的 BinaryTree 对象。

> **注意：** TestResult 类实现 IComparable 接口，并使用 Deflection 属性来比较 TestResult 对象的实例。因此，此树中的项按其 Deflection 属性值进行索引。

在此示例中，Remove 方法使用具有 Deflection 值 226 的 TestResult 对象进行测试。索引器使用具有 Deflection 值 114 的 TestResult 对象进行测试。

