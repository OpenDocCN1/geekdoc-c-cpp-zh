

{
    ...
}

public void WalkTree()
{
}
}
...

- 8. 在 WalkTree 方法中，添加代码，按顺序访问树中的每个节点并显示每个节点持有的值，方法是执行以下任务：
  - a. 如果 LeftTree 属性的值不为 null，则在 LeftTree 属性上递归调用 WalkTree 方法。
  - b. 使用 Console.WriteLine 语句将 NodeData 属性的值显示到控制台。
  - c. 如果 RightTree 属性的值不为 null，则在 RightTree 属性上递归调用 WalkTree 方法。

你的代码应类似于以下代码示例。

```csharp
public void WalkTree()
{
    // Recursive descent of the left tree.
    if (this.LeftTree != null)
    {
        this.LeftTree.WalkTree();
    }

    Console.WriteLine(this.NodeData.ToString());

    // Recursive descent of the right tree.
    if (this.RightTree != null)
    {
        this.RightTree.WalkTree();
    }
}
```

- 9. 在 WalkTree 方法之后，添加 Remove 方法以从树中删除值，如以下代码示例所示。您无需完全了解此方法的工作原理，因此可以手动键入此代码或使用 Mod12Remove 代码片段。

```csharp
public void Remove(TItem itemToRemove)
{
    // Cannot remove null.
    if (itemToRemove == null)
    {
        return;
    }

    // Check if the item could be in the left tree.
    if (this.NodeData.CompareTo(itemToRemove) > 0
        && this.LeftTree != null)
    {
        // Check the left tree.
        // Check 2 levels down the tree - cannot remove
        // 'this', only the LeftTree or RightTree properties.
        if (this.LeftTree.NodeData.CompareTo(itemToRemove) == 0)
        {
            // The LeftTree property has no children - set the
            // LeftTree property to null.
            if ((this.LeftTree.LeftTree == null)
                && this.LeftTree.RightTree == null)
            {
                this.LeftTree = null;
            }
            else // Remove LeftTree.
            {
                RemoveNodeWithChildren(this.LeftTree);
            }
        }
        else
        // Keep looking - call the Remove method recursively.
        this.LeftTree.Remove(itemToRemove);
    }

    // Check if the item could be in the right tree?
    if (this.NodeData.CompareTo(itemToRemove) < 0
        && this.RightTree != null)
    {
        // Check the right tree.
        // Check 2 levels down the tree - cannot remove
        // 'this', only the LeftTree or RightTree properties.
        if (this.RightTree.NodeData.CompareTo(itemToRemove) == 0)
        {
            // The RightTree property has no children - set the
            // RightTree property to null.
            if (this.RightTree.LeftTree == null
                && this.RightTree.RightTree == null)
            {
                this.RightTree = null;
            }
            else // Remove the RightTree.
            {
                RemoveNodeWithChildren(this.RightTree);
            }
        }
        else
        {
            // Keep looking - call the Remove method recursively.
            this.RightTree.Remove(itemToRemove);
        }
    }

    // This will only apply at the root node.
    if (this.NodeData.CompareTo(itemToRemove) == 0)
    {
        // No children - do nothing, a tree must have at least
        // one node.
        if ((this.LeftTree == null && this.RightTree == null))
        {
            return;
        }

        else // The root node has children.
        {
            RemoveNodeWithChildren(this);
        }
    }
}
```

- 若要使用代码片段，请键入 Mod12Remove，然后按两次 TAB 键。

- 10. 在 Remove 方法之后，添加 RemoveNodeWithChildren 方法以从树中删除包含子节点的节点，如以下代码示例所示。此方法由 Remove 方法调用。同样，您无需了解此代码的工作原理，因此可以手动键入此代码或使用 Mod12RemoveNodeWithChildren 代码片段。

```csharp
private void RemoveNodeWithChildren(Tree<TItem> node)
{
    // Check whether the node has children.
    if (node.LeftTree == null && node.RightTree == null)
    {
        throw new ArgumentException("Node has no children");
    }

    // The tree node has only one child - replace the
    // tree node with its child node.
    if (node.LeftTree == null ^ node.RightTree == null)
    {
        if (node.LeftTree == null)
        {
            node.CopyNodeToThis(node.RightTree);
        }
        else
        {
            node.CopyNodeToThis(node.LeftTree);
        }
    }
    else
    {
        // The tree node has two children - replace the tree node's value
        // with its "in order successor" node value and then remove the
        // in order successor node.
        {
            // Find the in order successor - the leftmost descendant of
            // its RightTree node.
            Tree<TItem> successor = GetLeftMostDescendant(node.RightTree);
            // Copy the node value from the in order successor.
            node.NodeData = successor.NodeData;
            // Remove the in order successor node.
            if (node.RightTree.RightTree == null &&
                node.RightTree.LeftTree == null)
            {
                node.RightTree = null; // The successor node had no
                // children.
            }
            else
            {
                node.RightTree.Remove(successor.NodeData);
            }
        }
    }
}
```

- 若要使用代码片段，请键入 Mod12RemoveNodeWithChildren，然后按两次 TAB 键。

- 11. 在 RemoveNodeWithChildren 方法之后，添加 CopyNodeToThis 方法，如以下代码示例所示。RemoveNodeWithChildren 方法调用此方法以将另一个节点的属性值复制到当前节点。您可以手动键入此代码或使用 Mod12CopyNodeToThis 代码片段。

```csharp
private void CopyNodeToThis(Tree<TItem> node)
{
    this.NodeData = node.NodeData;
    this.LeftTree = node.LeftTree;
    this.RightTree = node.RightTree;
}
```

- 若要使用代码片段，请键入 Mod12CopyNodeToThis，然后按两次 TAB 键。

- 12. 在 CopyNodeToThis 方法之后，添加 GetLeftMostDescendant 方法，如以下代码示例所示。RemoveNodeWithChildren 方法也调用此方法以检索树节点的最左侧后代节点。您可以手动键入此代码或使用 Mod12GetLeftMostDescendant 代码片段。

```csharp
private Tree<TItem> GetLeftMostDescendant(Tree<TItem> node)
{
    while (node.LeftTree != null)
    {
        node = node.LeftTree;
    }
    return node;
}
```

- 若要使用代码片段，请键入 Mod12GetLeftMostDescendant，然后按两次 TAB 键。

- 13. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 3: 为 BinaryTree 项目实现测试 harness

### 任务 1: 打开 GenericTypes 解决方案

注意：仅在您未能完成练习 2 时执行此任务。如果您已定义 IBinaryTree 接口并成功生成 Tree 类，请直接继续执行任务 3：完成测试 harness。

- 在 E:\Labfiles\Lab 12\Lab B\Ex3\Starter 文件夹中打开 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex3\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2: 导入 TestHarness 项目

注意：仅在您成功完成练习 2 时执行此任务。

- 1. 将 E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness 文件夹中的 TestHarness 项目导入 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“解决方案资源管理器”中，右键单击“解决方案 'GenericTypes' (1 项目)”，指向“添加”，然后单击“现有项目”。
  - b. 在“添加现有项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness 文件夹，单击 TestHarness.csproj，然后单击“打开”。

- 2. 在 TestHarness 项目中，更新对 BinaryTree 项目的引用：
  - a. 在“解决方案资源管理器”中，在 TestHarness 项目中，展开“引用”，右键单击 BinaryTree，然后单击“删除”。
  - b. 右键单击“引用”，然后单击“添加引用”。
  - c. 在“添加引用”对话框中，在“项目”选项卡上，单击 BinaryTree，然后单击“确定”。

