

当我们试图将所有可能性都塞进一个单一的 if 语句中时，理清所有逻辑会困难得多。例如，对于 isInFrontAndAboveAndRight 布尔值，我们可能会得到类似下面这样的语句：

```
void Update ()
{
    bool isInFrontAndAboveAndRight = (target.transform.position.y >
    transform.position.y && target.transform.position.z > transform.position.z &&
    ! target.transform.position.x < transform.position.x);
}
```

如此冗长的单一语句可能被视为不良风格。虽然有其他方法可以简化这一点，但保持简洁易读是最好的。

## 5.9 数组：初探

数组是组织良好的数据列表。可以把它想象成一个从零开始的编号列表，每次向列表中添加内容时就会多出一行。数组在许多场景中都很有用，因为它们被视为一个整体数据块。

例如，如果你想存储一堆最高分，你会想使用数组来完成。最初，你可能想要一个包含 10 个项目的列表。理论上，你可以使用以下代码来存储每个分数。

```
int score1;
int score2;
int score3;
int score4;
int score5;
int score6;
int score7;
int score8;
int score9;
int score10;
```

更糟糕的是，如果你需要处理每个值，就得编写一组按变量名处理每个变量的代码。要检查 score2 是否高于 score1，你需要专门编写一个函数来检查这两个变量，然后再交换它们。幸好有了数组。

### 5.9.1 固定大小数组

数组可以初始化为固定大小数组，也可以创建为可调整大小的数组；我们将在第 5.12 节中介绍这些类型的数组。固定大小数组更容易创建，因此我们先介绍它。动态数组需要一个更有趣的空间，即在使用前先实例化数组对象。

总的来说，数组是计算机编程的基础部分。没有数组，计算机就无法发挥其擅长的优势：快速且一致地重复执行简单任务。我们将在接下来的第 5.11 节和第 5.12 节中介绍几种不同类型的数组，并从最简单的类型开始：固定大小数组。

#### 5.9.1.1 基本示例

让我们从 Arrays 项目开始并打开场景。从理论上讲，这个概念很简单，但如果你使用以下代码并查看 Unity 3D 检查器面板中发生的情况，就会更容易理解正在发生什么。将此脚本附加到空场景中的 Main Camera 上，然后查看显示的内容。

```
using UnityEngine;
using System.Collections;
public class ArraysAFirstLook : MonoBehaviour
{
    public int[] scores = new int[10];
}
```

方括号的加入告诉编译器你正在创建一个 int 数组并将其命名为 scores。由于我们使用的是内置的 int 类型，数组中存储的每个值都会初始化为 0。在将新的 int[] 数组分配给 scores 数组之前，需要先创建它。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_246_0.png)

最好的部分是 scores 数组被视为一个单一对象来处理；我们稍后会解释这是什么意思。与其编写一个一次处理一个数值的函数，不如编写一个处理数组并一次处理所有数值的函数。我们将在第 7.94 节中介绍一种简单的排序方法。

将 int[10] 分配给数组会创建一个包含 10 个项目的数组。如你所料，你可以通过更改方括号中的数字来创建更大或更小的数组。分配给数组的大小没有任何限制。不过，应当遵循一些常识；包含万亿级数值的数组可能没什么用。

数组中的每个数据块都通过所谓的索引来定位。索引号是一个整数值，因为在数组的第一个和第二个条目之间请求一个值是没有意义的。数组也可以由 int 以外的类型创建。

```
public string[] strings = new string[10];
public float[] floats = new float[10];
```

这两条语句都创建了有效的数组类型。你也可以创建新的数据类型并为其创建数组。数组可以针对任何类型创建，而不仅仅是数字和字符串。这不一定是一个要求。我们可以使用任何有效的标识符来命名数组。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_247_0.png)

注意类型之间的差异很重要。Floats、ints 以及数字一般在创建时，数组中的默认值都为 0。而 Strings 则相反，数组中初始化为空；它们是 null，或者说没有分配任何值。你需要记住，数组的所有条目只能包含单一类型。因此，字符串数组只能包含字符串，int 数组只能包含 int，以此类推。

```
public string[] TopScoreList = new string[10];
```

使用复数命名的惯例确实能让变量名更易读，但绝不是识别数组所必需的。同样，由你来想出易读的变量名，使用复数来标识数组是个不错的选择。

```
public class MyClass
{
    public MyClass[] MyClasses = new MyClass[10];
}
```

这创建了一个名为 MyClass 的新类，在本示例中它是一个空类。MyClasses 语句的两边必须匹配。在上面的示例中，为 MyClass 类型创建了一个数组。不幸的是，由于 Unity 3D 不知道如何处理 MyClass，该数组不会在检查器面板中显示。稍后，我们将想出一些方法，使此类信息在 Unity 3D 中显示出来。

在 Unity 3D 中，当不分配数字来设置数组大小时，数组会变得更加有趣。我们可以将以下语句添加到已添加的其他变量列表中。

```
public GameObject[] MyGameObjects;
```

如果我们只是让数组保持未分配状态，之后就可以自由设置大小。选择 Main Camera，单击检查器面板右上角的锁定图标。这样可以防止在场景中选择其他对象时检查器发生变化。然后，选择场景中的其他对象，将它们拖放到检查器中的 MyGameObjects 变量上。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_248_0.png)

一旦对象被拖入数组，此操作就会设置数组的大小。然而，这并不意味着代码知道数组的大小。数组一旦创建，其大小就不容易更改。因此，我们如何知道数组中有多少个对象？可以通过数组类型的 .Length 属性来访问。

在 Start() 函数中，我们可以使用以下语句：

```
void Start ()
{
    Debug.Log (MyGameObjects.Length);
}
```

单击播放图标并观察控制台面板。Debug.Log 命令将打印出拖入数组的对象数量。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_249_0.png)

该数字应反映检查器面板中观察到的内容，即我们将对象拖入数组的情况。

```
6
UnityEngine.Debug:Log(Object)
ArraysAFirstLook:Start () (at Assets/ArraysAFirstLook.cs:16)
```

目前为止一切顺利，但我们该如何使用它呢？既然我们有了场景中游戏对象的数组，就可以在 for 循环中操作它们了。

```
void Start ()
{
    Debug.Log (MyGameObjects.Length);
    for (int i = 0; i < MyGameObjects.Length; i++)
        MyGameObjects [i].name = i.ToString ();
}
```

这段代码将数组中游戏对象的名称更改为数字。数组的 .Length 属性返回一个整数值，我们可以出于几个不同的原因使用它，最实际的用途是设置 for 循环的迭代次数。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_249_1.png)

