

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_91_0.png)

使用同名变量 MyVariable，并在为其赋予不同值后，我们会在 Console 面板中看到打印出不同的数字。这是因为标识符 MyVariable 无非就是它的值；它只是一个数字。换句话说，我们可以使用以下代码片段，从两个 print 输出中得到相同的结果。

```csharp
int MyVariable = 7;
print (MyVariable + MyVariable); //prints 14
print (7 + 7); //prints 14
```

如果我们想要混合使用变量，也可以这样做。因为 MyVariable 是一个整数值，我们可以像对待任何其他整数（或整数）一样对待它。这可以通过另一个 int 变量来最好地演示。

```csharp
int MyVariable = 7;
int MyOtherVariable = 3;
print (MyVariable * MyOtherVariable); //prints 21
print (MyVariable * 3); //prints 21
```

这里我们会从两个 print 函数中得到预期的 21，并在 Console 面板中打印出来。为了明确，MyVariable * MyOtherVariable 和 MyVariable * 3 是等价的；接下来，让我们考虑当我们将一个变量赋值给另一个变量时会发生什么：

```csharp
int MyVariable = 7;
int MyOtherVariable = 3;
print (MyVariable * MyOtherVariable); //prints 21
MyVariable = MyOtherVariable; //what's happening here?
print (MyVariable * MyOtherVariable);
```

现在 MyVariable 被赋予了 MyOtherVariable 的值。因此，让我们理清这个逻辑。MyOtherVariable 被赋予了值 3，所以如果我们给 MyVariable 赋予值 3，第二个 print 函数将返回 MyVariable * MyOtherVariable。这意味着它实际上只是 3 * 3，因此 9 将被打印到 Console 面板中。

### 3.10.3 将它们组合起来

我们已经为变量命名并给它们赋值了。是时候开始考虑如何将这些新概念应用到 Unity 3D 中的有用事物上了。因为变量可以作为它们存储的值来使用，我们需要看看这在 Unity 3D 中是如何工作的。

我们将从一个包含小球体的基本场景开始；我们会经常这样做。选择 GameObject → Create Other... → Sphere，一个球体将出现在你的场景中。创建一个名为 sphereController 的新 C# 文件，并将其分配给我们刚刚创建的球体。

接下来，在 MonoDevelop 中打开 sphereController 脚本。首先，我们将在类级别添加一个 public 变量。我们将在第 4.4.3 节中解释这一切的含义，但目前我们所做的是使这个变量对其余函数以及编辑器都可用。

```csharp
using UnityEngine;
using System.Collections;

public class sphereController : MonoBehaviour {
    public float control;

    //Use this for initialization
    void Start () {

    }

    //Update is called once per frame
    void Update () {

    }
}
```

你的代码应该看起来像上面那样。现在回到 Unity 3D，你应该在 Inspector 面板中看到 Control。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_92_0.png)

这个小东西里有一个 0，到目前为止这正是我们想要的。我们将在类中找到的 Update() 函数中使用这个变量。让我们将以下代码添加到 Update() 函数，看看它是如何工作的。

```csharp
void Update() {
    transform.position = new Vector3(Control, Control + Control,
    Control * Control);
}
```

这将移动球体，使其 x 位置仅仅是 Control 中的数字。y 值是 Control + Control，z 值是 Control * Control。要玩转这个，只需在 Hierarchy 面板中选择 Sphere，然后在 Inspector 面板中左键点击 + 拖动 Control 标签。按下顶部的 Play in Editor 按钮，观察当我们更改 Control 中存储的值时发生的更新。

当按下 Play 按钮时，我们附加到球体上的类会立即被实例化为一个对象。这个过程很容易被忽视和视为理所当然，但请记住，类是创建对象的蓝图。因此，每个附加到 GameObject 的类都告诉 Unity 3D 实例化该类并将其附加到 GameObject。因此，GameObject 会按预期行为。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_93_0.png)

在 Control 脚本中被修改的值将直接反映在 Inspector 顶部的 Transform 信息下的 Position 中。通过添加另一个变量，我们可以使这更加有趣。

```csharp
public float OtherControl;
```

在 public float Control; 的下一行添加另一个 public float OtherControl;，这将添加另一个我们可以滑动的值。

```csharp
void Update ()
{
    transform.position = new Vector3(
        Mathf.Sin(Control) * OtherControl,
        Mathf.Cos(Control) * OtherControl,
        Control * OtherControl);
}
```

玩一会儿这个；只需确保 OtherControl 是一个非 0 的值。你应该会看到一个螺旋球在移动，这要归功于 Mathf.Sin() 和 Mathf.Cos()。基本上，这两个 Mathf 函数返回 control 的正弦和余弦。我们现在已经看到了在 Unity 3D 中使用变量的一些基本示例。

上面代码的一种更易读的替代方案可能如下所示：

```csharp
void Update ()
{
    Vector3 vec = new Vector3();
    vec.x = Mathf.Sin(Control) * OtherControl;
    vec.y = Mathf.Cos(Control) * OtherControl;
    vec.z = Control * OtherControl;
    transform.position = vec;
}
```

另一个可能的选项是使用以下代码：

```csharp
void Update ()
{
    float x = Mathf.Sin(Control) * OtherControl;
    float y = Mathf.Cos(Control) * OtherControl;
    float z = Control * OtherControl;
    transform.position = new Vector3(x, y, z);
}
```

不同版本之间的细微差别需要对所涉及的不同数据类型有一定的理解。你刚刚接触到的变量正在以不熟悉的方式被使用。随着我们接触到更多样化的情况，这些不同的用法会变得更加清晰。随着我们在本书剩余部分中探索代码，我们将更加适应不同数据类型的独特用法。

当然，这里有很多东西可以尝试，最好自己动手试试。还有许多其他 Mathf 函数可以玩，但我们将把这留给第 6.5.1.2 节。目前，最好探索变量的行为以及我们如何使用它们。

### 3.10.4 我们学到了什么

我们一开始迈出的步伐非常小。有很多新概念需要你吸收，还有许多问题需要提出。如果到目前为止有任何不清楚的地方，请花点时间回去复习。

到目前为止，我们已经熟悉了一些与编写 C# 相关的基本术语。学习编程在某种程度上是学习新词汇，我们已经涵盖了关键字、一些运算符和变量。我们刚刚将一些变量添加到 C# 类对象中，并将其添加到 Unity 3D 场景中的一个对象。

变量，特别是数字，根据所存储的数字类型需要不同数量的内存。

C# 是一种 OOP 范式。每个类都是一个对象。一旦我们学会如何编写自己的对象，我们将学会如何读取其他对象，并可能开始理解 Unity 3D 库中所阐述的复杂性。

## 3.11 类型：初探

当我们给变量赋值如 `int i = 1;` 时，我们做了一个有趣的假设。我们假设使用 `1` 会自动推断出与变量类型匹配的值类型。计算机使用各种不同的数据类型来存储数字。

到目前为止，我们一直看到 `int` 这个词被频繁提及，尽管你知道 `int` 是什么。在我们的日常生活中，我们几乎不会认为数字 `1` 和 `1.0` 甚至单词 `one` 之间有任何区别。作为人类，我们可以轻松地将数字概念化为计量单位并在它们之间进行转换。单词 `one` 和数字 `1` 之间的转换对计算机来说并不那么容易。

关键字 `int` 是 integer 的缩写。整数是整数值。整数是 C# 的内置类型。基本上，这意味着整数是 C# 的基本组成部分。其他内置类型包括 `float`、`double`、`string`、`bool` 和 `object`。较少使用的内置类型是 `char`、`short` 和 `byte`。总共有 15 种不同的内置类型。所有这些，除了 `object` 和 `string`，都是值类型。

你能构建的每种数据类型都必须基于所有这些内置类型。创建所有这些 `float`、`double` 和 `bool` 的系统根植于计算的起源。还记得带孔的穿孔带和纸片吗？那些是 `1` 和 `0` 的记录，被输入计算机，以机械开关（开或关）的形式存储。这些模式代表数字、指令或逻辑。

今天，我们仍然使用相同的 `1` 和 `0` 系统，即二进制，只是我们不再需要在纸上打孔来告诉计算机该做什么。创建和存储指令的方法已经复杂得多，但 `1` 和 `0` 的原理仍然相同。这些被称为 `bit`；这个名称的一个可能来源是打孔卡上打完所有孔后留下的小纸屑。

### 3.11.1 值类型和引用类型

`int`、`float`、`double` 和 `bool` 是常用的值类型。这种用法模式的基础与存储和组织计算机内存的系统有关。当你谈论计算机存储时，你会使用 `megabyte` 或 `gigabyte` 这两个词。值类型存储有一个非常具体的目的：跟踪数值。

**注意：**单词 `mega` 指的是计算机中一个组件可以存储多少百万字节。`Giga` 表示正在存储多少十亿字节。你有没有想过字节到底是什么？

字节被称为 8 位无符号整数，或者是使用 8 位来形成一个数字的系统。这意味着它是一个整数，不像 `0`、`7` 或 `32.767`。单词 `unsigned` 表示该数字不能是负数，例如 `-512`。

在计算机术语中，`1` 或 `0` 称为一个 bit。我们不会详细介绍计算机如何使用 bit 进行计数，这本身是一件相当有趣的事情，可以自行学习。然而，重要的是要知道字节的范围是有限的，从 `0` 到 `255`。我只留给你一个想法：如果你使用二进制而不是十进制，你可以用 `10` 根手指数到 `1023`。你的手指可以用来表示一个 `10` 位无符号整数。计算机的计算能力曾经远比今天有限得多。在 `1980` 年代制造的 `8` 位游戏机拥有有限数量的颜色，确切地说是 `256` 种。这种限制基于处理器能够处理的位数。处理器拥有有限数量的晶体管，任何一时刻都只能使用其中一部分。不久之后，浮点协处理器被引入，它们拥有更大的数值范围，因为它们有接近 `32` 位可供使用。

在所有这些情况下，当你使用值类型时，该数字实际上作为 `1` 和 `0` 存储在计算机的 RAM 中。这应该被认为是非常了不起的。在过去，你需要经历重重困难来存储一个值。现在你只需输入 `float f = 3.1415926535;`，就可以精确到单个原子的宽度来测量宇宙的周长。

所有这些类型的共同点是它们作为单个元素存储。像 `double gigawatts = 1210000000.0;` 和 `double mint = 2.0;` 这样的大值使用相同数量的内存。

