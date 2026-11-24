

接口。将值 TItem 指定为类型参数（这是 Tree 类引用的类型参数）。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IList<TItem>,
    IBinaryTree<TItem> where TItem : IComparable<TItem>
{
    ...
}
```

- 4. 添加实现 IList 接口的方法和属性存根：
- 在类定义中，右键单击 IList，指向“实现接口”，然后单击“实现接口”。

Visual Studio 为接口中定义的每个方法生成方法存根，并将其添加到类文件的末尾。你将在本练习的后面部分添加代码来完成其中一些方法。

## 任务 3：为 Tree 类添加对索引项的支持

- 1. 在任务列表中，找到“TODO - 添加用于定义节点位置的成员”任务，然后双击此任务。
- 2. 删除“TODO - 添加用于定义节点位置的成员”注释，然后添加代码以定义名为 position 的私有整数成员。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IList<TItem>, IBinaryTree<TItem> where
    TItem : IComparable<TItem>
{
    ...
    public Tree<TItem> RightTree { get; set; }

    // Add a private integer variable position to define
    // the node's position in the tree.
    private int position;

    ...
}
```

- 3. 在类构造函数中，添加代码将 position 成员初始化为 -1。

注意：position 成员是树中项的索引。当你从树中添加或删除项时，将使树中任何后续元素的 position 成员失效。通过将 **position** 成员设置为 -1，你向树指示索引已变为无效。当应用程序尝试使用索引执行操作并遇到负值时，应用程序可以通过调用你将稍后添加的 **IndexTree** 方法来重新生成索引。

你的代码应类似于以下代码示例。

```
public Tree(TItem nodeValue)
{
    ...
    this.position = -1;
}
```

- 4. 在 **Add** 方法的开头，添加代码将 **position** 成员设置为 -1。

你的代码应类似于以下代码示例。

```
public void Add(TItem newItem)
{
    // If we're adding something, the position field will become
    // invalid. Reset position to -1.
    this.position = -1;
    ...
}
```

- 5. 在任务列表中，找到 **TODO - 将 position 成员设置为 -1** 任务，然后双击此任务。

此任务位于 **Remove** 方法中。

- 6. 删除 **TODO - 将 position 成员设置为 -1** 注释，然后添加代码将 **position** 成员设置为 -1。

你的代码应类似于以下代码示例。

```
public void Remove(TItem itemToRemove)
{
    ...
    // If we're deleting something, the position field will become
    // invalid. Reset position to -1
    this.position = -1;
    ...
}
```

- 7. 在任务列表中，找到 **TODO - 添加用于启用树索引的方法** 任务，然后双击此任务。此任务位于 Tree 类的末尾，在实用方法代码区域中。

- 8. 删除“TODO - 添加用于启用树索引的方法”注释，然后添加一个名为 IndexTree 的方法。此方法应接受一个名为 index 的整数参数，并返回一个整数值。向该方法添加代码以执行以下操作：

- a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 IndexTree 方法，并将结果赋给 index 变量。将 index 变量的当前值传递给 IndexTree 方法。
- b. 使用 index 参数的值更新本地 position 成员。
- c. 递增 index 参数。
- d. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 IndexTree 方法，并将结果赋给 index 参数。将 index 变量的当前值传递给 IndexTree 方法。
- e. 在方法末尾，返回 index 参数的值。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IList<TItem>, IBinaryTree<TItem> where
TItem : IComparable<TItem>
{
    ...
    #region Utility methods
    private int IndexTree(int index)
    {
        if (this.LeftTree != null)
        {
            index = this.LeftTree.IndexTree(index);
        }
        this.position = index;
        index++;
        if (this.RightTree != null)
        {
            index = this.RightTree.IndexTree(index);
        }
        return index;
    }
    #endregion
}
```

- 9. 在 **IndexTree** 方法之后，添加一个名为 **GetItemAtIndex** 的私有方法。此方法应接受一个名为 *index* 的整数参数，并返回一个 **Tree<TItem>** 对象。在该方法中，添加代码以执行以下操作：

- a. 如果 **position** 成员的值为 -1，则调用本地 **IndexTree** 方法。将 **0** 作为参数传递给 **IndexTree** 方法。
- b. 如果 **position** 成员的值大于 index 变量的值，则调用 **LeftTree** 属性的 **GetItemAtIndex** 方法并返回生成的值。将 *index* 参数的值传递给 **GetItemAtIndex** 方法。
- c. 如果 **position** 成员的值小于 index 变量的值，则调用 **RightTree** 属性的 **GetItemAtIndex** 方法并返回生成的值。将 **index** 参数的值传递给 **GetItemAtIndex** 方法。
- d. 在方法末尾，返回对当前对象的引用。

你的代码应类似于以下代码示例。

```
private Tree<TItem> GetItemAtIndex(int index)
{
    // Add the index values if they're not already there
    if (this.position == -1)
        this.IndexTree(0);

    if (this.position > index)
        return this.LeftTree.GetItemAtIndex(index);

    if (this.position < index)
        return this.RightTree.GetItemAtIndex(index);

    return this;
}
```

- 10. 在 **GetItemAtIndex** 方法之后，添加一个名为 **GetCount** 的私有方法。此方法应接受一个名为 *accumulator* 的整数参数，并返回一个整数值。向该方法添加代码以执行以下操作：

- a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 GetCount 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 GetCount 方法。
- b. 递增 accumulator 变量中的值。
- c. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 GetCount 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 GetCount 方法。
- d. 在方法末尾，返回 accumulator 变量的值。

你的代码应类似于以下代码示例。

```
private int GetCount(int accumulator)
{
    if (this.LeftTree != null)
    {
        accumulator = LeftTree.GetCount(accumulator);
    }
    accumulator++;
    if (this.RightTree != null)
    {
        accumulator = RightTree.GetCount(accumulator);
    }
    return accumulator;
}
```

## 任务 4：实现 IList<T> 接口的方法和属性

- 1. 找到 IndexOf 方法。此方法接受一个名为 item 的 TItem 对象，并返回一个整数值。

此方法应遍历树并返回一个值，该值指示树中 TItem 对象的索引。该方法当前引发 NotImplementedException 异常。

- 2. 将 IndexOf 方法中的代码替换为执行以下操作的代码：

- a. 如果 item 参数为 null，则返回值 -1。
- b. 如果 position 成员的值为 -1，则调用 IndexTree 方法，并将值 0 作为参数传递给 IndexTree 方法。
- c. 将 item 参数的值与本地 NodeData 属性值进行比较：

- i. 如果 item 参数的值小于 NodeData 属性中的值，且 LeftTree 参数为 null，则返回 -1。否则，返回对 LeftTree.IndexOf 方法的递归调用的结果，将 item 值传递给 IndexOf 方法。

- ii. 如果 item 参数的值大于 NodeData 属性中的值，且 RightTree 参数为 null，则返回 -1。否则，返回对 RightTree.IndexOf 方法的递归调用的结果，将 item 值传递给 IndexOf 方法。

> 提示 使用 CompareTo 方法比较 item 参数中的值和 NodeData 属性中的值。

- d. 在方法末尾，返回本地 position 成员的值。

你的代码应类似于以下示例。

```
public int IndexOf(TItem item)
{
    if (item == null) return -1;

    // Add the index values if they're not already there
    if (this.position == -1)
        this.IndexTree(0);

    // Find the item - searching the tree for a matching Node.
    if (item.CompareTo(this.NodeData) < 0)
    {
        if (this.LeftTree == null)
        {
            return -1;
        }
        return this.LeftTree.IndexOf(item);
    }
    if (item.CompareTo(this.NodeData) > 0)
    {
        if (this.RightTree == null)
        {
            return -1;
        }
        return this.RightTree.IndexOf(item);
    }
    return this.position;
}
```

