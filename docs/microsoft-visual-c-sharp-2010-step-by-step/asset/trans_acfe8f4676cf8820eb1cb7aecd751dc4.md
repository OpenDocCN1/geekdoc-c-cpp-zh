

`IEnumerable` 接口包含一个名为 `GetEnumerator` 的方法：

```
IEnumerator GetEnumerator();
```

`GetEnumerator` 方法应当返回一个实现 `System.Collections.IEnumerator` 接口的枚举器对象。枚举器对象用于遍历（枚举）集合中的元素。`IEnumerator` 接口指定了以下属性和方法：

```
object Current { get; }
bool MoveNext();
void Reset();
```

将枚举器视为指向列表中元素的指针。最初，指针指向第一个元素之前。你调用 `MoveNext` 方法将指针移动到列表中的下一个（第一个）项；如果实际上还有另一项，则 `MoveNext` 方法应返回 `true`，否则返回 `false`。你使用 `Current` 属性访问当前指向的项，并使用 `Reset` 方法将指针返回到列表中第一个项的 *之前*。通过使用集合的 `GetEnumerator` 方法创建枚举器，并反复调用 `MoveNext` 方法以及使用枚举器检索 `Current` 属性的值，你可以一次一个项地向前移动集合中的元素。这正是 `foreach` 语句所做的。因此，如果你想创建自己的可枚举集合类，必须在集合类中实现 `IEnumerable` 接口，并提供由集合类的 `GetEnumerator` 方法返回的 `IEnumerator` 接口的实现。

> **重要** 乍一看，由于名称相似，很容易混淆 `IEnumerable<T>` 和 `IEnumerator<T>` 接口。不要将它们搞混。

如果你很细心，会注意到 `IEnumerator` 接口的 `Current` 属性表现出非类型安全的行为，因为它返回的是 `object` 而不是特定类型。不过，你应该会很高兴地知道，Microsoft .NET Framework 类库还提供了泛型 `IEnumerator<T>` 接口，其 `Current` 属性返回的是 `T`。同样，还有一个包含 `GetEnumerator` 方法的 `IEnumerable<T>` 接口，该方法返回一个 `IEnumerator<T>` 对象。如果你要为 .NET Framework 2.0 或更高版本构建应用程序，在定义可枚举集合时应使用这些泛型接口，而不是使用非泛型定义。

> **注意** `IEnumerator<T>` 接口与 `IEnumerator` 接口还有其他一些区别；它不包含 `Reset` 方法，但扩展了 `IDisposable` 接口。

## 手动实现枚举器

在下一个练习中，你将定义一个实现泛型 `IEnumerator<T>` 接口的类，并为你在第 18 章“介绍泛型”中构建的二叉树类创建一个枚举器。在第 18 章中，你了解了遍历二叉树并显示其内容是多么容易。因此，你可能会认为定义一个以相同顺序检索二叉树中每个元素的枚举器是一件简单的事。遗憾的是，你错了。主要问题是，在定义枚举器时，你需要记住自己在结构中的位置，以便后续对 `MoveNext` 方法的调用可以适当地更新位置。递归算法（例如遍历二叉树时使用的算法）不适合在方法调用之间以易于访问的方式维护状态信息。出于这个原因，你将首先将二叉树中的数据预处理为更合适的数据结构（队列），并实际枚举该数据结构。当然，这种技巧对遍历二叉树元素的用户是隐藏的！

### 创建 TreeEnumerator 类

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开位于你“文档”文件夹中 \Microsoft Press\Visual CSharp Step By Step\Chapter 19\BinaryTree 文件夹下的 BinaryTree 解决方案。此解决方案包含你在第 18 章中创建的 BinaryTree 项目的可用副本。

- 3. 向项目添加新类：在“项目”菜单上，单击“添加类”。在“添加新项目 - BinaryTree”对话框的中间窗格中，选择“类”模板，在“名称”文本框中键入 TreeEnumerator.cs，然后单击“添加”。

- 4. TreeEnumerator 类为 Tree<TItem> 对象生成枚举器。为确保类是类型安全的，你必须提供类型参数并实现 `IEnumerator<T>` 接口。此外，类型参数必须是该类枚举的 Tree<TItem> 对象的有效类型，因此必须约束为实现 `IComparable<TItem>` 接口。

在显示 TreeEnumerator.cs 文件的“代码和文本编辑器”窗口中，修改 TreeEnumerator 类的定义以满足这些要求，如以下示例中加粗所示：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
}
```

- 5. 将以下三个私有变量（如下一所示，加粗）添加到 TreeEnumerator<TItem> 类中：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    private Tree<TItem> currentData = null;
    private TItem currentItem = default(TItem);
    private Queue<TItem> enumQueue = null!;
}
```

currentData 变量将用于保存对正在枚举的树的引用，currentItem 变量将保存 `Current` 属性返回的值。你将用从树的节点中提取的值填充 enumQueue 队列，MoveNext 方法将依次从此队列中返回每个项。default 关键字将在本章后面的“初始化使用类型参数定义的变量”部分中解释。

- 6. 添加一个接受名为 data 的单个 Tree<TItem> 参数的 TreeEnumerator 构造函数。在构造函数体中，添加一条语句，将 currentData 变量初始化为 data：

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
        ...
    }
}
```

- 7. 在构造函数后立即向 TreeEnumerator<TItem> 类添加名为 populate 的以下私有方法：

```
private void populate(Queue<TItem> enumQueue, Tree<TItem> tree)
{
    if (tree.LeftTree != null)
    {
        populate(enumQueue, tree.LeftTree);
    }

    enumQueue.Enqueue(tree.NodeData);

    if (tree.RightTree != null)
    {
        populate(enumQueue, tree.RightTree);
    }
}
```

此方法遍历二叉树，并将其包含的数据添加到队列中。所使用的算法与第 18 章中描述的 Tree<TItem> 类中的 WalkTree 方法所用的算法类似。主要区别在于，该方法不再将 NodeData 值输出到屏幕，而是将这些值存储在队列中。

- 8. 返回到 TreeEnumerator<TItem> 类的定义。在类声明中的 `IEnumerator<TItem>` 接口的任意位置右键单击，指向“实现接口”，然后单击“显式实现接口”。

此操作将为 `IEnumerator<TItem>` 接口的方法生成存根，并将其添加到类的末尾。它还为 `IDisposable` 接口生成 `Dispose` 方法。

> 注意 `IEnumerator<TItem>` 接口继承自 `IEnumerable` 和 `IDisposable` 接口，因此它们的方法也会出现。事实上，属于 `IEnumerator<TItem>` 接口的唯一项是泛型 `Current` 属性。`MoveNext` 和 `Reset` 方法属于非泛型 `IEnumerator` 接口。`IDisposable` 接口在第 14 章“使用垃圾回收和资源管理”中有所描述。

- 9. 检查已生成的代码。属性和方法的主体包含仅抛出 NotImplementedException 的默认实现。你将在以下步骤中用真实实现替换此代码。

- 10. 使用此处加粗显示的代码替换 `MoveNext` 方法的主体：

```
bool System.Collections.IEnumerator.MoveNext()
{
    if (this.enumQueue == null)
    {
        this.enumQueue = new Queue<TItem>();
        populate(this.enumQueue, this.currentData);
    }

    if (this.enumQueue.Count > 0)
    {
        this.currentItem = this.enumQueue.Dequeue();
        return true;
    }

    return false;
}
```

枚举器的 `MoveNext` 方法的目的实际上是双重的。第一次调用时，它应初始化枚举器使用的数据并推进到要返回的第一个数据项。（在第一次调用 `MoveNext` 之前，`Current` 属性返回的值是未定义的，并应导致异常。）在此示例中，初始化过程包括实例化队列，然后调用 populate 方法以用从树中提取的数据填充队列。

对 `MoveNext` 方法的后续调用应只是遍历数据项，直到不再有剩余项，在此示例中从队列中出队项直到队列为空。请务必牢记，`MoveNext` 并不实际返回数据项——那是 `Current` 属性的目的。`MoveNext` 所做的全部工作就是更新

