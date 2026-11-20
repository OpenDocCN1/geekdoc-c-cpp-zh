

```
void Start ()
{
    SomeBool = (1 == 1);
    int a = 1;
    int b = 3;
    SomeBool = (a == b);
    if (SomeBool)
    {
        transform.Rotate (new Vector3 (45f, 0f, 0f));
    }
}
```

变量 SomeBool 在语句右侧求值后变为 true。在赋值之前，它保持赋值前的状态。如果在编辑器的 Inspector 面板中将 SomeBool 变量留空（未勾选），运行游戏时它会自动勾选。同样，我们还可以展示以下内容

```
void Start ()
{
    if (true) {
        transform.Rotate(new Vector3(45f, 0f, 0f));
    }
}
```

if 语句后面总是跟着一对圆括号 ()，其后是一对花括号：{}。圆括号中的内容告诉编译器是否执行随后花括号中的内容。如果圆括号中的内容为 false，则忽略花括号中的内容。

```
public class Example : MonoBehaviour {
    public bool SomeBool;
    //Use this for initialization
    void Start ()
    {
        if (SomeBool)
            transform.Rotate(new Vector3(45f, 0f, 0f));
    }
}
```

如你所料，在运行游戏前将 SomeBool 设置为 true，则挂载该脚本的对象将绕 x 轴旋转 45 度。否则，游戏启动时立方体不会旋转。请自行测试并观察结果。

```
void Update ()
{
    if (SomeBool) {
        transform.Rotate(new Vector3(45f, 0f, 0f));
    }
}
```

将代码移入 Update () 函数后，你就能在游戏运行时旋转立方体；目前我们还没有让它旋转回来的代码，所以这只是一个只能使用一次的技巧。稍后我们将学习如何使其更有趣。

控制布尔值设置的方式有很多种。关键字 if 最常用于控制逻辑流程。简单来说，如果某个条件为 true，则执行某个操作；否则，C# 会忽略该语句并继续执行，正如我们所观察到的。如果我们想要执行相反的操作呢？

### 4.11.3.1 非！

如果我们要查找 false 值来触发代码求值，则需要查找非 true 来对 if 语句求值。这段代码会略有不同，因为它包含了 ! 运算符。

```
void Start ()
{
    if (!SomeBool)
    {
        transform.Rotate(new Vector3(45f, 0f, 0f));
    }
}
```

此更改会反转 if 语句的行为。在对 if 语句求值时，如果 SomeBool 为 false，则花括号内的代码会被求值。在这种情况下，这被称为“非”。非运算符查找 false 值来确定是否对 if 语句求值，或者更准确地说，它将 SomeBool 读取为其非值。

我们还可以用另一种方式配合另一个相等运算符使用此功能。

```
void Start ()
{
    int a = 1;
    int b = 1;
    SomeBool = (a != b);
}
```

!= 运算符读作“不等于”，它检查以下内容并返回 false。当 a = 1 且 b = 1 时，两者相等。SomeBool 在询问：a 是否不等于 b？答案是 false：a 并非不等于 b。这种逻辑可能有点别扭，但它与英语语法中的双重否定相同。

## 4.11.4 流程图

流程图（有时也称为活动图）常用于绘制算法或逻辑流程。这使得程序员办公室里的白板成为一种可视化工作空间，用于测试概念以编写代码。现有软件可以反向工程代码并构建流程图，以帮助可视化代码的执行位置。

20 世纪 70 年代，IBM 的 Paul Morrison 撰写了一本关于面向流程编程的书。这本书提出了通过连线连接的节点之间传递数据来编写软件的理念。不幸的是，这一概念尚未普及，传统的书面代码仍然占据主导地位。该概念依然强大，学习流程图的工作原理很有帮助。

流程图包含三个部分：开始和结束、逻辑以及序列。迄今为止我们编写的代码如下所示：

```
void Update ()
{
    int i = 1;
    if (i < 10)
    {
        Debug.Log("i is less than 10");
    }
}
```

这段代码可以转换为带有以下图表的节点：

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_158_0.png)

然而，使用某些图表方案时，容易丢失一些清晰度。向图表中添加的数据越多，可能会变得越令人困惑。但是，以一般形式来看，所使用的逻辑及其应用结果更容易理解。

正因如此，一些程序员选择使用流程图来绘制复杂问题。一旦你能够从头到尾追踪数据的行为，就更清楚你的代码必须做什么。使用流程图作为指南，你在开始编写代码时可以更好地了解代码必须完成什么。

游戏设计师也应该能够用流程图来解释特定的设计决策。当怪物出现时，游戏设计师必须能够用简单的逻辑解释接下来会发生什么。用户界面甚至计算机的 AI 行为也是如此。所有这些游戏事件都可以从将流程图作为设计决策基础中受益。

## 4.11.5 关系运算符

布尔值也可以通过比较值来设置。用于比较两个不同值的运算符称为关系运算符。我们使用 ==（等于符号）来检查值是否相同；也可以使用 !=（不等于）来检查两个变量是否不同。这与上一节中的 ! 运算符工作方式类似。

程序员更常检查一个值是否大于或小于另一个值。他们通过使用 >（大于）和 <（小于）来实现这一点。我们还可以使用 >=（大于或等于）和 <=（小于或等于）。让我们看几个使用示例。首先，让我们添加一个名为 change 的 public int 变量。当你选择带有附加 Example.cs 脚本的立方体时，它应该出现在 Inspector 面板中。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_159_0.png)

然后，在 if 语句中添加以下圆括号参数。然后用我们迄今所学的内容填充花括号，将 transform.position 设置为新向量。这次我们将代码添加到 Update () 函数中，因为按帧求值时更容易观察。

```
public class Example : MonoBehaviour
{
    public int change;

    void Update ()
    {
        bool changed = change > 10;
        if (changed) {
            transform.position = new Vector3(3f, 0f, 0f);
        }
    }
}
```

创建一个名为 changed 的 bool，然后将其值赋为 change 大于 10。在 if 语句中，我们可以根据 changed 是 true 还是 false 来决定是否求值内容。我们可以通过跳过创建和赋值 change，直接将条件添加到 if 语句的参数中来缩短此代码，如下所示。

```
void Update ()
{
    if (change > 10) {
        transform.position = new Vector3(3f, 0f, 0f);
    }
}
```

这个 bool 会使代码更易读或更难读，这取决于你阅读和理解代码所做操作的难易程度。大多数程序员更倾向于省略额外的 bool changed = change > 10;，因为这意味着需要阅读的代码行更少。两个版本都是完全有效的；由你根据自己的技能决定使用哪个。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_160_0.png)

运行游戏时，你应该能够点击并拖动 change 变量来增加或减少其值。一旦 change 的值大于 10，立方体就会跳转到 if 语句中设置的位置。

将 change 降低到 10 以下不会让立方体返回。这是因为我们只有一条语句在 change 值高于 10 时移动它。当 if 返回非 true 时，要执行另一组代码，我们需要使用 else 关键字。

### 4.11.5.1 否则

else 关键字跟在 if 正在求值的花括号之后。在这里，我们添加了 else，将 transform.position 设置为 new Vector3(0,0,0)，将立方体的位置设置为世界原点。

```csharp
void Update ()
{
    if (change > 10) {
        transform.position = new Vector3(3f, 0f, 0f);
    } else {
        transform.position = new Vector3(0f, 0f, 0f);
    }
}
```

再次运行代码并调整 change 的值，当 change 高于 10 时立方体会跳转到新位置，当值小于 10 时则会移回原点。但是，将值设置为恰好 10 不会满足 if 语句。要实现这一点，我们需要使用以下代码。

```csharp
void Update ()
{
    if (change >= 10) {
        transform.position = new Vector3(3f, 0f, 0f);
    } else {
        transform.position = new Vector3(0f, 0f, 0f);
    }
}
```

将 if 语句设置为 change >= 10 表示，如果数字是 10 或以上，则语句条件为 true，并对 if 语句的第一部分求值。否则，对语句 else 部分封装的区域求值。这种逻辑允许存在两种状态。如果我们需要检查多个条件是否成立，那么我们还需要另一种情况。

```csharp
void Update ()
{
    if (change >= 10) {
        transform.position = new Vector3(3f, 0f, 0f);
    }
}
```

