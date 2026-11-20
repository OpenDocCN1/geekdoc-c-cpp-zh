

现在我们可以用一个更有用的函数来替换 print ("Time Up");。一旦我们掌握了诀窍，就会开始用建筑块替换方块，但我们将把这留给艺术家，下面的代码目前可以作为一个很好的示例。

```
GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
box.transform.position = new Vector3(Counter * 2f, 0, 0);
NextTime = Time.fixedTime + Delay;
Counter--;
Debug.Log("Times Up");
```

这小段代码会在场景原点周围缓慢地生成一个新立方体。我们使用 Counter 乘以 2，因此每个盒子对象将沿 x 坐标出现在不同的位置。

![](img/c2d973d966e3bd0374c67db0671bafd0_293_0.png)

你可以通过降低我们刚刚添加的 Delay 值来加快过程。如果我们希望在每个计数器间隔创建多个盒子，该怎么办？这个目标可以通过在 if 语句内运行 while 或 for 语句来实现。

```
public float NextTime;
public float Delay = 0.5f;
public int Counter = 10;
```

添加 for 循环是实现这一点的最简单方法。UnityEngine.Random.Range(); 是一个新函数，它返回介于第一个参数和第二个参数之间的数字。我们只是在测试这个，所以可以用任何数字开始。

![](img/c2d973d966e3bd0374c67db0671bafd0_294_0.png)

好的，看起来一切都按我们预期的那样工作。我们应该取出在 Random.Range() 中使用的数字，并将它们转换为更多可在编辑器中使用的公共参数。

```
public float NextTime;
public float Delay = 0.5f;
public int Counter = 10;
public int MinimumHeight = 1;
public int MaximumHeight = 10;
public float XSpacing = 0.5f;
public float YSpacing = 0.5f;
```

添加更多变量来控制间距也会使这更加有趣。

![](img/c2d973d966e3bd0374c67db0671bafd0_294_1.png)

通过调整一些参数，你可以仅用代码构建出这样的东西！我们应该将这么多变量暴露给编辑器的原因是为了允许创作自由。我们对任何系统做得越参数化，就能对数字的含义进行越多的探索。

```
if (Counter > 0 && Time.fixedTime > NextTime)
{
    int vertical = UnityEngine.Random.Range(MinimumHeight, MaximumHeight);
    for (int i = 0; i < vertical; i++)
    {
        GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
        box.transform.position = new Vector3(Counter * XSpacing, i * YSpacing, 0);
    }
    NextTime = Time.fixedTime + Delay;
    Counter--;
    Debug.Log("Times Up");
}
```

如果你觉得大胆冒险，可以给立方体堆叠添加第二个维度。

![](img/c2d973d966e3bd0374c67db0671bafd0_295_0.png)

看看这个。最初只是一个立方体生成系统，现在变成了一个3D像素艺术城市生成器。

```
if (Counter > 0 && Time.fixedTime > NextTime)
{
    for (int i = 0; i < 10 ; i++)
    {
        int vertical = UnityEngine.Random.Range(MinimumHeight, MaximumHeight);
        for (int j = 0; j < vertical; j++)
        {
            GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
            Vector3 position = new Vector3()
            {
                x = Counter * XSpacing,
                y = j * YSpacing,
                z = i * ZSpacing
            };
            box.transform.position = position;
        }
    }
    NextTime = Time.fixedTime + Delay;
    Counter--;
    Debug.Log("Times Up");
}
```

如果我们在这上面花更多时间，甚至可以在生成每个立方体时通过设置其周围的缩放和位置，在大立方体上添加小立方体。我们现在不深入探讨这个；我把这留给你自己去玩。

## 5.13.2 我们学到了什么

我们开始构建更复杂的系统。向类添加函数并在 for 循环中使用它们是一种相当灵活且可重用的设置。这里重要的是要了解编写复杂系统的思考过程。我们从一行代码开始，确保那行代码可用，然后再添加一两行。经过几次迭代，我们从一个简单的计时器变成了一个小立方体形状的像素城市景观。

我们在阅读论坛和下载的资源中的函数时，应该能更自如地阅读复杂的算法。如果遇到新事物，我们应该能够想出一些搜索词来弄清楚我们在看什么。

## 5.14 升级：进入酷炫内容

我们比大多数开始学习编程的人走得更远。到现在，你应该能够阅读一些代码并大致了解它的工作原理。我们已经度过了学习编写 C# 的一些艰难开端，但事情即将变得更加有趣。

程序员用来节省时间的巧妙技巧即将开始发挥作用。如果你有时间，应该回顾第 1 章到第 4 章，以加强对我们一直在学习的核心概念的掌握。

还有一个有趣的话题尚未在任何章节中找到位置。如果你在 Unity 3D 中打开 MagicComponent 项目，你将能够看到一些有趣的行为。假设场景中有一个附加了组件的对象。我们将看一下称为 FirstComponents 的东西，它附加在一个立方体上。

如果主相机有一个附加的组件，其中有几个变量分别设置为 FirstComponent 和 SecondComponent，我们如何将 GameObject 的组件添加到检查器面板中的那个槽位？当然，我们拖动它！

![](img/c2d973d966e3bd0374c67db0671bafd0_296_0.png)

因此，即使变量不是 GameObject，你仍然可以将场景中的对象拖入检查器面板。Unity 3D 足够聪明，能够找到与检查器中槽位相同类型的组件。

此功能还意味着，场景中对象上的任何变量更改都将与持有该变量的 Magic.cs 类建立直接连接。这意味着几件奇怪的事情。首先，场景中的对象是实例，但它们处于一种相当奇怪的悬置状态。其次，变量之间的连接存储在场景文件中的某些魔法数据中。

这种奇怪的悬置状态意味着，当你在编辑器中将一个类拖到对象上时，它会立即被实例化。这种行为不寻常，因为这只发生在 Unity 3D 编辑器中，你的播放器和完成的游戏从未有过这种行为。该类实例化一个对象并将其附加到场景中的 GameObject 上，就好像你使用了 GameObject.Instance() 甚至 new FirstComponent()，或者也许是 Component.Add()，并将其添加到了场景中的 GameObject 上。

Start() 和 Update() 函数没有被调用这一事实意味着游戏没有在运行。然而，该类仍然是由 Assets 目录中的 .cs 文件创建的实例化对象。有一些编辑器脚本在游戏可能未运行时也会运行。编辑器脚本通常用于帮助游戏设计师。

编辑器脚本可以用于专门为 Unity 3D 编辑器创建工具和其他有趣的界面。这些通常在游戏运行时不会运行。我们不应该过度深入 Unity 3D 特定的技巧，因为这会分散我们学习更多 C# 的精力，但如果我们想为 Unity 3D 构建自己的 C# 工具，知道该寻找什么也是很有趣的。

Magic.cs 中的变量在不需要运行 GameObject.Find() 或 Transform.Find() 的情况下就对场景中的对象有一个句柄，这一奇怪事实意味着场景文件中有很多事情在发生。所有这些实际上都存储在 meta 文件中，这些文件在你与他人合作处理 Unity 3D 项目时似乎会出现。

这些 meta 文件是 Unity 3D 场景文件中对象之间这些魔法数据连接所必需的。当然，其他文件设置和项目设置也存储在这些 meta 文件中。如果你打开其中一个，你会发现许多称为 GUIDs 的东西，它代表全局唯一标识符，它们在 meta 文件中用于查找场景中的特定对象并向其应用设置。

不久以前，游戏引擎仅通过 GUID 引用场景中的一切。今天，它们至少从视图中隐藏了，但它们仍然影响着我们作为游戏程序员的生活。我们不能仅通过名称来引用特定对象。如果你有几个名为 GameObject 的对象，那么你将很难记住哪个对象实际上拥有你要找的数据。正因为如此，一切都被分配了 GUID，事情就是这样。

