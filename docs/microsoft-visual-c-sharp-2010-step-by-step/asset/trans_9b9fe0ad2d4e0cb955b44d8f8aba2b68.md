

## 泛型和约束

偶尔，你会希望确保泛型类所使用的类型参数标识的类型提供某些方法。例如，如果你正在定义 PrintableCollection 类，你可能希望确保存储在该类中的所有对象都具有 Print 方法。你可以通过使用约束来指定此条件。

通过使用约束，你可以将泛型类的类型参数限制为实现特定接口集的类型，因此提供这些接口定义的方法。例如，如果 IPrintable 接口定义了 Print 方法，你可以这样创建 PrintableCollection 类：

```
public class PrintableCollection<T> where T : IPrintable
```

当你使用类型参数生成此类时，编译器会检查用于 T 的类型是否实际实现了 IPrintable 接口，如果类型未实现，则会停止并出现编译错误。

## 创建泛型类

.NET Framework 类库包含若干可直接使用的泛型类。你也可以定义自己的泛型类，这正是你将在本节中做的事情。在这样做之前，我先提供一些背景理论。

## 二叉树理论

在以下练习中，你将定义并使用一个表示二叉树的类。这是一个实用练习，因为这个类恰好是 System.Collections.Generic 命名空间中缺失的类。二叉树是一种有用的数据结构，用于各种操作，包括非常快速地对数据进行排序和搜索。有关二叉树的细节有大量著作，但本书的目的不是详细介绍二叉树。相反，我们只查看相关细节。如果你感兴趣，应该参考 Donald E. Knuth 编写的《计算机程序设计艺术，第 3 卷：排序和搜索》（Addison-Wesley Professional，第 2 版，1998 年）。

二叉树是一种递归（自引用）数据结构，可以为空，也可以包含三个元素：一个通常称为节点的数据元素，以及两个本身也是二叉树的子树。这两个子树通常分别称为左子树和右子树，因为它们通常分别描绘在节点的左侧和右侧。每个左子树或右子树要么为空，要么包含一个节点和其他子树。在理论上，整个结构可以无限延续。以下图像显示了一个小二叉树的结构。

![](img/463ad6792591f4a313df4fe3bda5f9d3_389_0.png)

当你使用二叉树对数据进行排序时，其真正的威力才会显现出来。如果你从同一类型的无序对象序列开始，你可以构建一个有序二叉树，然后遍历树以按有序序列访问每个节点。将项目 I 插入有序二叉树 T 的算法如下所示：

```
If the tree, T, is empty
Then
    Construct a new tree T with the new item I as the node, and empty left and right subtrees
Else
    Examine the value of the current node, N, of the tree, T
    If the value of N is greater than that of the new item, I
    Then
        If the left subtree of T is empty
        Then
            Construct a new left subtree of T with the item I as the node, and empty left and right subtrees
        Else
            Insert I into the left subtree of T
        End If
    Else If
        If the right subtree of T is empty
        Then
            Construct a new right subtree of T with the item I as the node, and empty left and right subtrees
        Else
            Insert I into the right subtree of T
        End If
    End If
End If
End If
```

请注意，此算法是递归的，它会调用自身将项目插入左子树或右子树，具体取决于项目的值与树中当前节点的值相比如何。

注意 表达式“大于”的定义取决于项目和节点中的数据类型。对于数值数据，“大于”可以是简单的算术比较，而对于文本数据，它可以是字符串比较；但是，其他形式的数据必须拥有自己的比较值方式。这将在即将到来的“使用泛型构建二叉树类”部分中更详细地讨论。

如果你从一个空二叉树和一个无序对象序列开始，你可以遍历无序序列，使用此算法将每个对象插入二叉树，从而得到一棵有序树。下一张图像显示了从一组五个整数构建树的过程步骤。

![](img/463ad6792591f4a313df4fe3bda5f9d3_390_0.png)

构建有序二叉树后，你可以通过依次访问每个节点并打印找到的值来按顺序显示其内容。实现此任务的算法也是递归的：

```
If the left subtree is not empty
Then
Display the contents of the left subtree
End If
Display the value of the node
```

```
If the right subtree is not empty
Then
Display the contents of the right subtree
End If
```

以下图像显示了输出树的过程步骤。请注意，整数现在按升序显示。

![](img/463ad6792591f4a313df4fe3bda5f9d3_391_0.png)

## 使用泛型构建二叉树类

在以下练习中，你将使用泛型定义一个能够容纳几乎任何类型数据的二叉树类。唯一的限制是，数据类型必须提供一种在不同实例之间比较值的方法。

二叉树类是一种你可能在许多不同应用程序中发现有用的类。因此，你将将其实现为类库，而不是作为独立的应用程序。然后，你可以在其他地方重用此类，而无需复制源代码并重新编译它。类库是一组存储在程序集中的已编译类（以及结构和委托等其他类型）。程序集通常是带有 .dll 后缀的文件。其他项目和应用程序可以通过向其程序集添加引用，然后使用 using 语句将其命名空间带入作用域，来使用类库中的项目。你将在测试二叉树类时执行此操作。

## System.IComparable 和 System.IComparable<T> 接口

将节点插入二叉树的算法要求你将要插入的节点的值与树中已有的节点进行比较。如果你使用的是 int 等数值类型，可以使用 <、> 和 == 运算符。但是，如果你使用的是前几章中描述的 Mammal 或 Circle 等其他类型，该如何比较对象呢？

如果你需要创建一个类，该类要求你能够根据某种自然（或可能不自然）的顺序比较值，则应该实现 IComparable 接口。此接口包含一个名为 CompareTo 的方法，该方法接受一个指定要与当前实例进行比较的对象的参数，并返回一个整数，指示比较结果，如下表所示。

| 值 | 含义 |
| --- | --- |
| 小于 0 | 当前实例小于参数的值。 |
| 0 | 当前实例等于参数的值。 |
| 大于 0 | 当前实例大于参数的值。 |

例如，考虑在第 7 章“创建和管理类和对象”中描述并在此处重现的 Circle 类：

```
class Circle
{
    public Circle(int initialRadius)
    {
        radius = initialRadius;
    }

    public double Area()
    {
        return Math.PI * radius * radius;
    }

    private double radius;
}
```

你可以通过实现 System.IComparable 接口并提供 CompareTo 方法，使 Circle 类“可比较”。在此示例中，CompareTo 方法根据圆的面积比较 Circle 对象。面积较大的圆被认为大于面积较小的圆。

```
class Circle : System.IComparable
{
    ...
}
```

