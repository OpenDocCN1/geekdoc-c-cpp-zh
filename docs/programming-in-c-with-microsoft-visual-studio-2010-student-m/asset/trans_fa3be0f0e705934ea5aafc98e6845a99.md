

```csharp
private List<T> data = new List<T>();
public void FillList(params T[] items)
{
    foreach (var datum in items)
        data.Add(datum);
}
IEnumerator<T> IEnumerable<T>.GetEnumerator()
{
    foreach (var datum in data)
        yield return datum;
}
IEnumerator IEnumerable.GetEnumerator()
{
    throw new NotImplementedException();
}
}
```

如果你检查 GetEnumerator 方法，应该会注意到它看起来并不返回 IEnumerator<T> 类型。相反，它会遍历 data 数组中的项，并逐个返回每个项。关键点在于使用 yield 关键字。yield 关键字指示每次迭代应返回的值。你可以将 yield 语句视为暂时停止方法，并将值传回给调用方。当调用方需要下一个值时，GetEnumerator 方法将从上次停止的点继续，循环一遍，然后生成下一个值。最终，数据耗尽，循环结束，GetEnumerator 方法终止。此时，迭代完成。

这并非通常意义上的普通方法。GetEnumerator 方法中的代码定义了一个迭代器。编译器使用此代码生成 IEnumerable<T> 接口的实现，该实现包含 Current 属性和 MoveNext 方法。此实现与 GetEnumerator 方法指定的功能完全匹配。你看不到此生成的代码，但可以使用 yield 语句来减少必须编写的代码量，并降低出错的可能性。可以以通常方式调用迭代器生成的枚举器，如下面的代码示例所示。

```csharp
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");
foreach (string word in bc)
{
    Console.WriteLine(word);
}
```

此代码仅按下面的代码示例所示顺序显示 `bc` 对象的内容。

```
Twas, brillig, and, the, slithy, toves
```

如果你想提供替代的迭代机制以不同顺序呈现数据，可以实现其他实现 `IEnumerable` 接口的属性，并使用迭代器返回数据。例如，下面的代码示例展示了 `BasicCollection<T>` 类的 `Backwards` 属性，该属性按逆序发出列表中的数据。

```csharp
class BasicCollection<T> : IEnumerable<T>
{
    ...
    public IEnumerable<T> Backwards
    {
        get
        {
            for (int i = data.Count - 1; i >= 0; i--)
            {
                yield return data[i];
            }
        }
    }
}
```

下面的代码示例展示了如何调用此属性。

```csharp
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");

foreach (string word in bc.Backwards)
{
    Console.WriteLine(word);
}
```

此代码按逆序显示 `bc` 对象的内容，如下面的代码示例所示。

```
toves, slithy, the, and, brillig, Twas
```

问题：如何将迭代器与属性结合使用来公开枚举器？

## 其他阅读材料

有关迭代器的详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192975 上的 Iterators（C# 编程指南）页面。

有关 **yield** 关键字的详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192976 上的 yield（C# 参考）页面。

## 实验：构建和枚举自定义集合类

- 练习 1：实现 IList<TItem> 接口
- 练习 2：通过编写代码实现枚举器
- 练习 3：使用迭代器实现枚举器

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：90 分钟

### 目标

完成本实验后，你将能够：

- 在泛型集合类中实现 IList<T> 接口。
- 创建实现 IEnumerator<T> 接口的枚举器。
- 使用迭代器实现枚举器。

### 简介

在本实验中，你将在自定义集合类中实现 IList<T> 接口。然后，你将向此集合类添加枚举器。

### 实验设置

对于本实验，你将使用可用的虚拟机环境。在开始本实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

### 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_290_0.png)

用于存储和呈现排序数据的 Tree 类工作良好，但当前不支持 .NET Framework 中集合类所期望的完整功能。Fabrikam, Inc. 构建的许多工程应用程序都需要此功能。你被要求扩展 BinaryTree 类并添加必要的功能。

### 练习 1：实现 IList<TItem> 接口

支持通过索引访问对象的集合类应实现 IList<T> 接口。Tree 集合类已提供部分此类功能，但你必须实现此接口指定的其他方法。

在本练习中，你将在 BinaryTree 类中实现泛型 IList<T> 接口。你将向该类添加以下方法和属性：

- Add。此方法将向树中添加一项。该项将根据其值插入到适当位置。
- Clear。此方法将返回一个空的 BinaryTree 对象。
- Contains。此方法将返回一个布尔值，以指示二叉树是否包含指定项。
- CopyTo。此方法将引发 NotSupportedException 异常。
- GetEnumerator。在本练习中，此方法将引发 NotImplementedException 异常，但将在练习 2 中实现。
- IndexOf。此方法将在二叉树中搜索指定项并返回其索引，如果未找到该项，则返回 -1。
- Insert。此方法将引发 NotSupportedException 异常，因为它不适用于排序数据。
- Remove。此方法将从二叉树中删除指定项。
- RemoveAt。此方法将从二叉树中删除指定索引处的项。
- Count。此方法将返回二叉树中的项数。
- IsReadOnly。此属性将始终返回 false。
- Item。此属性将返回指定索引处的项。此属性的 set 访问器将引发 NotSupportedException 异常。

本练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 修改 Tree 类以实现 IList<TItem> 接口。
- 3. 为 Tree 类添加对项索引的支持。
- 4. 实现 IList<T> 接口的方法和属性。
- 5. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

#### 任务 1：打开 CustomCollections 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio® 2010。
- 3. 在 E:\Labfiles\Lab 13\Ex1\Starter 文件夹中打开 CustomCollections 解决方案。

#### 任务 2：修改 Tree 类以实现 IList<TItem> 接口

- 1. 查看任务列表。
- 2. 在任务列表中，找到“TODO - 实现泛型 IList<TItem> 接口”任务，然后双击此任务。此任务位于 Tree 类中。
- 3. 删除“TODO - 实现泛型 IList<TItem> 接口”注释，然后修改类定义以实现泛型 IList 接口。将 TItem 指定为类型参数（这是 Tree 类引用的类型参数）。
- 4. 添加实现 IList 接口的方法和属性存根。Visual Studio 为接口中定义的每个方法生成方法存根，并将其添加到类文件末尾。你将在本练习后面为其中一些方法添加代码以完成它们。

#### 任务 3：为 Tree 类添加对项索引的支持

- 1. 在任务列表中，找到“TODO - 添加成员以定义节点位置”任务，然后双击此任务。
- 2. 删除“TODO - 添加成员以定义节点位置”注释，然后添加代码以定义名为 position 的私有整数成员。
- 3. 在类构造函数中，添加代码以将 position 成员初始化为 -1。

> 注意：position 成员是树中项的索引。当你向树中添加或删除项时，将使树中任何后续元素的 position 成员失效。通过将 position 成员设置为 -1，你指示树索引已变为无效。当应用程序尝试使用索引执行操作并遇到负值时，应用程序可以通过调用你稍后将添加的 IndexTree 方法来重新生成索引。

- 4. 在 Add 方法开头，添加代码以将 position 成员设置为 -1。
- 5. 在任务列表中，找到“TODO - 将 position 成员设置为 -1”任务，然后双击此任务。此任务位于 Remove 方法中。

