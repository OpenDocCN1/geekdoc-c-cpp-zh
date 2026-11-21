

## 简单迭代器

以下 BasicCollection<T> 类说明了实现迭代器的原则。该类使用 List<T> 对象来保存数据，并提供 FillList 方法来填充此列表。还要注意，BasicCollection<T> 类实现了 IEnumerable<T> 接口。GetEnumerator 方法是通过使用迭代器实现的：

```
using System;
using System.Collections.Generic;
using System.Collections;

class BasicCollection<T> : IEnumerable<T>
{
    private List<T> data = new List<T>();

    public void FillList(params T[] items)
    {
        foreach (var datum in items)
        {
            data.Add(datum);
        }
    }

    IEnumerable<T> IEnumerable<T>.GetEnumerator()
    {
        foreach (var datum in data)
        {
            yield return datum;
        }
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        // Not implemented in this example
        throw new NotImplementedException();
    }
}
```

GetEnumerator 方法看似简单直接，但值得仔细审视。首先要注意的是，它似乎并不返回 IEnumerator<T> 类型。相反，它遍历 data 数组中的项，逐一返回每个项。关键点在于使用 yield 关键字。该关键字指示每次迭代应返回的值。如果有帮助，你可以将 yield 语句视为暂时停止方法，并将值传回给调用方。当调用方需要下一个值时，GetEnumerator 方法将从中断处继续，循环并产生下一个值。最终，数据耗尽，循环结束，GetEnumerator 方法终止。此时，迭代完成。

请记住，这并非通常意义上的普通方法。GetEnumerator 方法中的代码定义了一个迭代器。编译器使用此代码生成 IEnumerator<T> 类的实现，其中包含 Current 方法和 MoveNext 方法。此实现与 GetEnumerator 方法指定的功能完全匹配。你实际上看不到此生成的代码（除非反编译包含已编译代码的程序集），但为了所带来的便利性和减少需要编写的代码，这是一笔小小的代价。你可以以通常方式调用迭代器生成的枚举器，如以下代码块所示，该代码块显示刘易斯·卡罗尔的诗歌《荒诞诗》第一行中的单词：

```
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");
foreach (string word in bc)
{
    Console.WriteLine(word);
}
```

此代码仅按以下顺序输出 bc 对象的内容：

Twas, brillig, and, the, slithy, toves

如果你想提供替代的迭代机制以不同顺序呈现数据，可以实现额外的属性，这些属性实现 IEnumerable 接口并使用迭代器来返回数据。例如，此处所示的 BasicCollection<T> 类的 Reverse 属性，以逆序发出列表中的数据：

```
class BasicCollection<T> : IEnumerable<T>
{
    ...
    public IEnumerable<T> Reverse
    get
    {
        for (int i = data.Count - 1; i >= 0; i--)
        {
            yield return data[i];
        }
    }
}
```

可以按以下方式调用此属性：

```
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");
foreach (string word in bc.Reverse)
{
    Console.WriteLine(word);
}
```

此代码以逆序输出 bc 对象的内容：

toves, slithy, the, and, brillig, Twas

## 使用迭代器为 Tree<TItem> 类定义枚举器

在下一个练习中，你将使用迭代器实现 Tree<TItem> 类的枚举器。与前一组练习不同，前一组练习要求 MoveNext 方法将树中的数据预处理为队列，而在此处，你可以定义一个使用更自然的递归机制来遍历树的迭代器，类似于第 17 章中讨论的 WalkTree 方法。

## 向 Tree<TItem> 类添加枚举器

- 1. 使用 Visual Studio 2022，打开位于文档文件夹中 \\Microsoft Press\\CSBS\\Chapter 19\\IterateBinaryTree 文件夹的 BinaryTree 解决方案。此解决方案包含你在第 17 章中创建的 BinaryTree 项目的另一份副本。

- 2. 在代码和文本编辑器窗口中打开 Tree.cs 文件。然后修改 Tree<TItem> 类的定义，使其实现 IEnumerable<TItem> 接口，如此处加粗所示：

```
public class Tree<TItem> : IEnumerable<TItem> where TItem : IComparable<TItem>
{
    ...
}
```

- 3. 将鼠标悬停在类定义中的 IEnumerable<TItem> 接口上。在出现的下拉上下文菜单中，选择“显式实现所有成员”以将 IEnumerable<TItem>.GetEnumerator 和 IEnumerable.GetEnumerator 方法添加到类的末尾。

- 4. 找到泛型 IEnumerable<TItem>.GetEnumerator 方法。按以下代码中加粗所示替换 GetEnumerator 方法的内容：

```
IEnumerator<TItem> IEnumerable<TItem>.GetEnumerator()
{
    if (this.LeftTree is not null)
    {
        foreach (TItem item in this.LeftTree)
        {
            yield return item;
        }
    }

    yield return this.NodeData;

    if (this.RightTree is not null)
    {
        foreach (TItem item in this.RightTree)
        {
            yield return item;
        }
    }
}
```

乍一看可能并不明显，但此代码遵循与你在第 17 章中用于列出二叉树内容的相同递归算法。如果 LeftTree 不为空，第一个 foreach 语句会隐式对其调用 GetEnumerator 方法（即你当前正在定义的方法）。此过程将持续，直到找到没有左子树的节点。此时，NodeData 属性中的值会被 yield，并且以同样的方式检查右子树。当右子树耗尽时，过程会回溯到父节点，输出父节点的 NodeData 属性并检查父节点的右子树。此操作将持续，直到整个树都被枚举且所有节点都已输出。

## 测试新的枚举器

- 1. 在解决方案资源管理器中，右键单击 BinaryTree 解决方案，指向“添加”，然后选择“现有项目”。

- 2. 在“添加现有项目”对话框中，移到 \\Microsoft Press\\VCSBS\\Chapter 19\\BinaryTree\\EnumeratorTest 文件夹，选择 EnumeratorTest 项目文件，然后选择“打开”。这是你之前在本章中为测试手动开发的枚举器而创建的项目。

- 3. 在解决方案资源管理器中右键单击 EnumeratorTest 项目，然后选择“设为启动项目”。

- 4. 在解决方案资源管理器中，展开 EnumeratorTest 项目的 Dependencies 文件夹，然后展开 Projects 文件夹。右键单击 BinaryTree 引用，然后选择“删除”。

- 5. 在“项目”菜单上，选择“添加项目引用”。

- 6. 在“引用管理器 – EnumeratorTest”对话框的左窗格中，展开 Projects 节点并选择 Solution。在中间窗格中，选择 BinaryTree 项目。然后选择“确定”。

> 注意 这三个步骤可确保 EnumeratorTest 项目引用正确版本的 BinaryTree 程序集。它应使用通过迭代器实现枚举器的程序集，而不是本章前一组练习中创建的版本。

- 7. 在代码和文本编辑器窗口中显示 EnumeratorTest 项目的 Program.cs 文件。

- 8. 审查 Program.cs 文件中的 Main 方法。回顾测试早期枚举器时，此方法会实例化一个 Tree<int> 对象，向其中填充一些数据，然后使用 foreach 语句显示其内容。

- 9. 生成解决方案，并在必要时更正任何错误。

- 10. 在“调试”菜单上，选择“启动但不调试”。程序将运行并以与之前相同的顺序显示值：-12, -8, 0, 5, 5, 10, 10, 11, 14, 15

- 11. 按 Enter 键并返回到 Visual Studio 2022。

