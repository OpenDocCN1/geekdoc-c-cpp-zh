

![](img/c2d973d966e3bd0374c67db0671bafd0_393_0.png)

假设 NumMonsters 设置为 10 左右，运行游戏，MonsterGenerator 会在 x 和 z 方向随机放置一片球形怪物。作为替代方案，我们本可以使用 Start() 函数将定位信息放在怪物自身内部。

## 6.15.2 单步执行 MonsterGenerator

我们在第 4.12.9 节中介绍了断点，但这里是回顾如何使用断点来查看代码运行情况的好时机。为什么每个怪物都出现在不同的位置？让我们在“for”语句内的第一行附近添加一个断点。

```
GameObject sphere = GameObject.CreatePrimitive(PrimitiveType.Sp
sphere.AddComponent<
Vector3 pos = ne
x = Random.Ran
z = Random.Ran
};
sphere.transform
```

- 快速操作和重构... Ctrl+.
- 重命名... Ctrl+R, Ctrl+R
- 删除和排序 using 语句 Ctrl+R, Ctrl+G
- 查看定义 Alt+F12
- 转到定义 F12
- 转到实现 Ctrl+F12
- 查找所有引用 Shift+F12
- 查看调用层次结构 Ctrl+K, Ctrl+T
- 创建单元测试
- 断点 >
- 运行到光标处 Ctrl+F10
- 在交互窗口中执行 Ctrl+E, Ctrl+E
- 代码片段 >

这里，我在添加 Monster 组件的那一行上设置了断点。按下运行按钮，并将 Visual Studio 附加到 Unity 3D。

![](img/c2d973d966e3bd0374c67db0671bafd0_394_0.png)

在 MonoDevelop 中，选择“运行”→“开始调试”，然后在弹出的面板中选择 Unity 3D。返回 Unity 3D 编辑器并按下播放按钮。你可能会发现 Unity 3D 中没有太多动静，这意味着 MonoDevelop 已经获取了 Unity 3D 的线程，并在断点处将其保持住。

开始单步执行代码。按下键盘上的 F10 键，箭头将逐行通过“for”语句。按下一次后，你会注意到高亮行开始在你的代码上移动。同时注意，在代码下方打开的调用堆栈和局部变量窗口中填充了数据。

单击单词“sphere”。该单词的每个实例都会被高亮显示，并打开一个新对话框，显示新 sphere 对象的详细信息。将光标悬停在“sphere”上方，以调出包含 sphere 对象信息的弹出窗口。

```
for (int i = 0; i < numMonsters; i++)
{
    GameObject sphere = GameObject.CreatePrimitive(PrimitiveType.Sphere);
    sphere.AddComponent<Monster>();
    Vector3 pos = new Vector3
    {
        x = Random.Range(-10, 10),
        y = Random.Range(-10, 10),
        z = Random.Range(-10, 10)
    };
    sphere.transform.position = pos;
}
```

再次单步执行，我们将获得名为 pos 的新 Vector3 的详细信息，我将其用作“position”的缩写。按 F10 单步执行一次，移动到下一行。

![](img/c2d973d966e3bd0374c67db0671bafd0_394_1.png)

重要的是要理解，数据并不是在创建它的那一行上就被填充的。只有在使用 F10 再单步执行一行后，数据才会被填充。

![](img/c2d973d966e3bd0374c67db0671bafd0_394_2.png)

再单步执行几次，并允许创建几个怪物。在每次迭代中，pos 的值都会变为不同的值。

![](img/c2d973d966e3bd0374c67db0671bafd0_395_0.png)

继续按 F10，你将能够跟踪代码的执行流程，因为每一行都会再次高亮。每次执行该行时，来自 Random.Range() 函数的值都会不同。因此，代码会在 MonsterGenerator() 周围散布怪物。Unity 和 Visual Studio 相当紧密地绑定在一起。Unity 陷入调试模式，而 Visual Studio 正在保持对 Unity 活动的控制。要释放 Unity，脱离 Visual Studio 的控制，请按下“停止调试”按钮。

![](img/c2d973d966e3bd0374c67db0671bafd0_395_1.png)

这将使 Unity 从 Visual Studio 的调试器中释放出来，两个应用程序将再次独立运行。将 Visual Studio 连接到 Unity 可以让你在游戏运行时彻底检查代码是如何更新的，这是一个查找 bug 并确定其来源的强大工具。

设置对象初始位置的选项取决于程序员。由你来决定在何处设置新对象的位置。这种灵活性让你可以决定代码如何以及何时执行。

## 6.15.3 Gizmos

单步执行代码对理解代码如何执行大有帮助，但可视化事物的移动过程可能更有帮助。正因如此，Unity 3D 为我们提供了大量工具来实现这一目标。

Unity 3D 将其辅助对象称为“Gizmos”。可视化数据是通过使用 Gizmos 在场景中绘制线条和形状来实现的。在其他游戏引擎中，这可能被称为 DrawDebugLine 或 DrawDebugBox。在 Unity 3D 中，工程师添加了 Gizmos 类。该类的成员包括 DrawLine 和 DrawBox。

可以通过代码构建彩色线条、盒子、球体和其他对象。如果我们想从怪物绘制一条线到目标，可以在两者之间使用一条线，这样我们知道怪物可以“看到”它的下一顿饭。在脑海中可视化向量在做什么是很困难的。让 Unity 3D 在场景中显示它们，使向量数学更容易理解。

### 6.15.3.1 基本示例

在 Working With Vectors_Scene 中打开附加到同名游戏对象上的 Gizmo 脚本，查看需要两个参数或引数的 DrawLine() 函数。第一个参数是起始向量，后跟结束向量。在 Gizmo 脚本中，OnDrawGizmos() 位于 Start() 和 Update() 函数之后。OnDrawGizmos() 可以放在 Start() 或 Update() 函数之前或之后，但为了保持条理，我们将在预构造函数之后添加它。

```
public class Gizmos : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
    }

    // Update is called once per frame
    void Update()
    {
    }

    private void OnDrawGizmos()
    {
    }
}
```

为了了解发生了什么，请使用“游戏对象”→“创建其他”→“球体”菜单创建一个新的 Sphere 游戏对象，然后在 Inspector 面板中添加 Gizmos.cs 组件。要绘制 Gizmo，我们需要选择要使用的 Gizmo。

![](img/c2d973d966e3bd0374c67db0671bafd0_396_0.png)

当我们以“Gizmos.”开头时，会看到一个可以尝试的相当长的列表。多亏了 MonoDevelop，很容易弄清楚这些是如何使用的。每个函数都有相当明确的线索，说明使用了什么数据类型以及它们的用途。

```
void Gizmos.DrawCube(Vector3 center, Vector3 size)
Draw a solid box with center and size.
```

从“DrawCube”开始，系统会提示输入一个用于立方体中心的 Vector3 和另一个用于立方体大小的 Vector3。要在 Gizmos 中实现 DrawCube 成员函数，请输入以下参数：

![](img/c2d973d966e3bd0374c67db0671bafd0_397_0.png)

Gizmo 将以 Vector3.zero（即场景原点）作为中心点进行绘制，大小为 Vector3 (1, 2, 3)，使对象宽 1 个单位、高 2 个单位、深 3 个单位。Gizmo 很有趣，因为它们代表了一些非常有用的调试工具。Gizmo 不会在游戏中绘制，它们仅在编辑器的场景视图中可见。

### 6.15.3.2 DrawRay

其他一些 Gizmo 函数需要我们尚未遇到的数据类型，例如矩形和射线。稍加探测，我们就能弄清楚它们的工作原理。让我们从 DrawRay 开始。我们会看到（Ray ray 作为其参数。我们可以从一个新的 Ray 开始（我们将获得一个 Vector3 原点和一个 Vector3 方向））。

```
Ray ray = new Ray();
ray.origin = Vector3.zero;
ray.direction = Vector3.up;
Gizmos.DrawRay(ray);
```

