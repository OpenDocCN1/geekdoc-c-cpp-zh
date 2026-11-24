

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_233_0.png)

二叉树非常适合对数据进行排序。如果你从同一类型的无序对象序列开始，可以构建一棵有序二叉树，然后遍历树以按有序序列访问每个节点。以下代码示例显示将项 I 插入有序二叉树 T 的算法。

```
If the tree, T, is empty
Then
Construct a new tree T with the new item I as the node, and empty
left and
right subtrees
Else
Examine the value of the current node, N, of the tree, T
If the value of N is greater than that of the new item, I
Then
If the left subtree of T is empty
Then
Construct a new left subtree of T with the item I as the node,
and
empty left and right subtrees
Else
Insert I into the left subtree of T
End If
Else
If the right subtree of T is empty
Then
Construct a new right subtree of T with the item I as the node,
and
empty left and right subtrees
Else
Insert I into the right subtree of T
End If
End If
End If
```

请注意，此算法是递归的，它会根据项的值与树中当前节点的值的比较结果，调用自身将项插入左子树或右子树。

> 注意：大于表达式的定义取决于项和节点中的数据类型。对于数值数据，大于可以是简单的算术比较；对于文本数据，它可以是字符串比较。但是，其他形式的数据必须提供其自身的值比较方式。在此练习中，你将使用 IComparable 接口的 CompareTo 方法来比较元素。

如果你从空二叉树和无序对象序列开始，可以遍历无序序列，使用此算法将每个对象插入二叉树，从而得到一棵有序树。以下图像显示从一组五个整数构建树的过程步骤。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_235_0.png)

构建有序二叉树后，可以通过依次访问每个节点并打印找到的值，按顺序显示其内容。实现此任务的算法也是递归的，如以下代码示例所示。

```
If the left subtree is not empty
Then
    Display the contents of the left subtree
End If
Display the value of the node
If the right subtree is not empty
Then
    Display the contents of the right subtree
End If
```

以下图像显示显示树的过程步骤。请注意，整数现在按升序显示。

输出：-2

输出：-2, 1

输出：-2, 1, 1

输出：-2, 1, 1, 5

输出：-2, 1, 1, 5, 6

## 练习 1：定义泛型接口

在此练习中，你将为名为 IBinaryTree 的泛型二叉树定义一个接口。该接口将指定以下方法：

- Add。此方法将向树中添加一项。
- Remove。此方法将从树中移除第一个具有指定值的项。
- WalkTree。此方法将按排序顺序显示树的内容。

此练习的主要任务如下：

- 1. 打开 GenericTypes 解决方案。
- 2. 定义泛型 IBinaryTree 接口。

## 任务 1：打开 GenericTypes 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹中的 GenericTypes 解决方案。

## 任务 2：定义泛型 IBinaryTree 接口

- 1. 查看任务列表。
- 2. 在任务列表中，找到“TODO - 定义 IBinaryTree 接口”任务，然后双击该任务。该任务位于 IBinaryTree.cs 文件中。
- 3. 在 **BinaryTree** 命名空间中，定义一个名为 **IBinaryTree** 的新泛型公共接口。此接口应采用名为 **TItem** 的单个类型参数。指定类型参数必须实现泛型 **IComparable** 接口。
- 4. 在 **IBinaryTree** 接口中，定义以下公共方法：
  - a. Add 方法，它接受名为 newItem 的 TItem 对象作为参数，且不返回值。
  - b. Remove 方法，它接受名为 itemToRemove 的 TItem 对象作为参数，且不返回值。
  - c. WalkTree 方法，它不接受参数，且不返回值。
- 5. 生成解决方案并更正任何错误。

## 练习 2：实现泛型接口

在此练习中，你将创建一个名为 BinaryTree 的泛型二叉树类型，该类型实现 IBinaryTree 接口。

此练习的主要任务如下：

- 1. 打开 GenericTypes 解决方案。
- 2. 创建 Tree 类。

## 任务 1：打开 GenericTypes 解决方案

**注意：** 仅在无法完成练习 1 时才执行此任务。如果已成功定义 IBinaryTree 接口，请直接继续执行任务 2：创建 Tree 类。

- 打开 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹中的 GenericTypes 解决方案。

## 任务 2：创建 Tree 类

- 1. 在 BinaryTree 项目中，添加一个名为 Tree 的新类。
- 2. 修改 Tree 类定义。此类应为公共泛型类，采用名为 TItem 的单个类型参数并实现 IBinaryTree 接口。TItem 类型参数必须实现泛型 IComparable 接口。
- 3. 向 Tree 类添加以下自动属性：
  - a. 名为 NodeData 的 TItem 属性。
  - b. 名为 LeftTree 的泛型 Tree<TItem> 属性。
  - c. 名为 RightTree 的泛型 Tree<TItem> 属性。
- 4. 向 Tree 类添加公共构造函数。构造函数应接受名为 nodeValue 的单个 TItem 参数。构造函数应使用 nodeValue 参数初始化 NodeData 成员，然后将 LeftTree 和 RightTree 成员设置为 null。
- 5. 在构造函数之后，定义名为 Add 的方法。此方法应接受 TItem 对象作为参数，但不返回值。
- 6. 在 Add 方法中，添加代码以将 newItem 对象插入树中适当位置，执行以下任务：
  - a. 将 newItem 对象的值与 NodeData 属性的值进行比较。两项均实现 IComparable 接口，因此使用 NodeData 属性的 CompareTo 方法。如果两项值相同，CompareTo 方法返回零；如果 NodeData 属性的值大于 newItem 对象的值，则返回正值；如果 NodeData 属性的值小于 newItem 对象的值，则返回负值。
  - b. 如果 newItem 对象的值小于 NodeData 属性的值，执行以下操作将 newItem 对象插入左子树：
    - i. 如果 LeftTree 属性为 null，则对其进行初始化并将 newItem 对象传递给构造函数。
    - ii. 如果 LeftTree 属性不为 null，则递归调用 LeftTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
  - c. 如果 newItem 对象的值大于或等于 NodeData 属性的值，执行以下操作将 newItem 对象插入右子树：
    - i. 如果 RightTree 属性为 null，则对其进行初始化并将 newItem 对象的值传递给构造函数。
    - ii. 如果 RightTree 属性不为 null，则递归调用 RightTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
- 7. 在 Add 方法之后，添加另一个名为 WalkTree 的公共方法，该方法不接受任何参数且不返回值。
- 8. 在 WalkTree 方法中，添加代码，按顺序访问树中的每个节点并显示每个节点持有的值，执行以下任务：
  - a. 如果 LeftTree 属性的值不为 null，则在 LeftTree 属性上递归调用 WalkTree 方法。
  - b. 使用 Console.WriteLine 语句将 NodeData 属性的值显示到控制台。
  - c. 如果 RightTree 属性的值不为 null，则在 RightTree 属性上递归调用 WalkTree 方法。
- 9. 在 WalkTree 方法之后，添加 Remove 方法以从树中删除值，如以下代码示例所示。无需完全了解此方法的工作原理，因此可以手动键入此代码或使用 Mod12Remove 代码片段。

```
public void Remove(TItem itemToRemove)
{
    // Cannot remove null.
    if (itemToRemove == null)
    {
        return;
    }
```

