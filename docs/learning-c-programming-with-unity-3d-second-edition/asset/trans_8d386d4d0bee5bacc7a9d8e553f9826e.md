

为了让 CreatePrimitive 知道要创建什么，我们使用 PrimitiveType.Cube，它属于 PrimitiveType；从技术上讲，它是一个枚举，但稍后会详细介绍。然后，如前面在 while 循环中所见，我们正在递增 numCubes 变量，以确保 while 循环不会失控运行。

```csharp
public class UsingLoops : MonoBehaviour
{
    int numCubes = 0;
    private void Start()
    {
        while (numCubes < 10)
        {
            GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
            box.transform.position = new Vector3(numCubes * 2.0f, 0, 0);
            numCubes++;
        }
    }
}
```

要告诉每个立方体在哪里创建，我们通过将 box 设置为 new Vector3() 来移动每个立方体到新位置。在 Vector3() 中，我们将取 numCubes 的值并将其乘以 2.0f，以确保每个立方体被移动到不同的 x 位置。从逻辑上讲，numCubes 的每次迭代都会递增 1。因此，在第一次执行时，我们将得到 0 * 2.0f，结果为 0。然后，在 while 循环的第二次迭代中，结果将是 1 * 2.0f，接着是 2 * 2.0f，依此类推，直到 numCubes 大于 10。

每次评估 while 循环时，box 都会指向一个新的立方体原始体实例。while 循环的上一次迭代会忘记之前的 box 实例，box 引用的是哪个实例变得非常重要，因为当我们考虑不一定想要处理我们思考的每个 box 游戏对象实例时，这一点很关键。

![](img/c2d973d966e3bd0374c67db0671bafd0_198_0.png)

在场景中运行代码会产生一长串 10 个立方体。

一个好奇的人应该会问，“CreatePrimitive 是从哪里来的？”答案在 UnityEngine.dll 中。GameObject 将是创建游戏中任何对象的主要关注点，正如名称所暗示的那样。通过在 Visual Studio 的解决方案资源管理器中右键单击 GameObject 来查看其定义，我们发现一个有前途的 CreatePrimitive() 函数。这与我们在前面章节中找到 Vector3() 的方式相关。

```csharp
GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);

// Parameters:
// type
// The type of primitive object to create.
[FreeFunction("GameObjectBindings::CreatePrimitive")]
public static GameObject CreatePrimitive(PrimitiveType type);
//
```

CreatePrimitive() 函数期望一个 PrimitiveType 作为参数。单击程序集浏览器窗口中找到的 PrimitiveType，您将看到以下代码集。

```csharp
GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);

// Summary:
// The various primitives that can be created using the GameObject function.
public enum PrimitiveType
{
    // Summary:
    // A sphere primitive.
    Sphere = 0,

    // Summary:
    // A capsule primitive.
    Capsule = 1,
    // ...
```

这里有一个名为 PrimitiveType 的枚举。其中包含 Sphere、Capsule、Cylinder、Cube 和 Plane。每个都是 PrimitiveType 内的一个值。枚举是 C# 大量使用的另一种通用类型，我们将在第 6.6.1 节中介绍。GameObject 类中的 CreatePrimitive 函数后面跟着：GameObject。这意味着它正在为您创建一个 GameObject 以供访问。我们将在开始编写自己的类和带有返回类型的函数时了解这一点。

NOTE: 在互联网上查找事物也是很大的帮助。有很多人在问与您相同的问题。如果您找不到所需内容，那么您可能只是问错了问题，或者以晦涩的方式表述。要查找 CreatePrimitive 的信息，请使用 Google 搜索 “CreatePrimitive Unity” 以获得一些快速的可能答案。

在大多数情况下，答案将是简短且晦涩的，但它们至少可以作为您可能需要在自己的代码中查找的示例，以完成您试图完成的任务。

这次讨论现在可能有点难以消化，所以我们将坚持我们开始时的小块内容，稍后再回到更深层次的图景。目前，让我们回到弄清楚更多关于循环的内容。

## 4.12.7 循环嵌套

我们创建了一排立方体，但如何创建一个立方体网格呢？

我们将编写两个 for 循环，一个嵌套在另一个之中。第一个 for 循环将使用 int i = 0，第二个将使用 int j = 0 作为它们的初始化参数。然后我们将 numCubes 保留为可在编辑器中更改的 public int。如果我们在检查器中将 numCubes 设置为 10，那么每个 for 循环将迭代 10 次。

```csharp
public int numCubes = 10;
private void Start()
{
    ...
    for (int i = 0; i < numCubes; i++)
    {
        for (int j = 0; j < numCubes; j++)
        {
            GameObject box = GameObject.CreatePrimitive(PrimitiveType.Cube);
            box.transform.position = new Vector3(i * 2.0f, j * 2.0f, 0);
        }
    }
}
```

只有在第二个 for 循环中才需要创建 box；然后，在 Vector3 的 x 和 y 值中，我们将做一些之前做过的相同数学运算。这次我们将使用 int y 变量作为 x，使用 j 作为 y 来创建网格。此声明在两个 for 循环之间创建行和列关系。当一个循环遍历行时，行内的另一个循环会用立方体填充列。

![](img/c2d973d966e3bd0374c67db0671bafd0_200_0.png)

跳转到 Unity 3D 编辑器的场景面板，查看按下播放按钮时生成的立方体网格。当第一个 for 循环开始时，它会进入其内部的第二个 for 循环。只有在第二个 for 循环完成创建 10 个 box 的语句后，它才会返回第一个 for 循环并进入下一次迭代。另外，由于我们将 numBoxes 改为 10，我们编写的第一个 while() 循环将被跳过，因为 numCubes 不小于 10。还值得注意的，while() 循环中出现的 numCubes++ 不在 for() 循环中。for() 循环中的这一行会创建一个失控循环，因为循环终止条件永远不会满足。

## 4.12.8 失控循环

循环经常会导致失控函数。没有任何停止条件的 while 循环会导致 Unity 3D 冻结。以下显示了一些条件，这些条件会立即导致 Unity 3D 在该行停止且永远不会完成帧。添加任何这些条件都会停止 Unity 3D，您将不得不通过任务管理器结束 Unity 3D 应用程序。

```csharp
while (true)
{
}
```

```csharp
for ( ; ; )
{
}
```

在某些情况下，这些条件被一些程序员出于特定原因使用，但他们总是有某种方法跳出函数。使用 return 或 break 可以防止循环永远运行。这些关键字被称为跳转语句。值得注意的是，return 关键字通常用于将数据发送到另一个函数。如果没有函数等待数据，最好使用 break。

```csharp
while (true)
{
    return;
}
```

```csharp
for ( ; ; )
{
    break;
}
```

return 和 break 之间存在特定的行为差异。使用 return 时，您正在停止整个函数。使用 break 时，您只停止 break 所在的代码块。

```csharp
Debug.Log("Starting");
for ( ; ; )
{
    Debug.Log("before break");
    break;
    Debug.Log("after the break");
}
Debug.Log("Ending");
```

首先，我们会收到几条警告，告知我们有些不可达代码。然而，这并不妨碍我们测试在控制台面板上打印的结果。

![](img/c2d973d966e3bd0374c67db0671bafd0_202_0.png)

我们确实得到了 `for()` 循环之前的第一行以及 `break` 命令之前的行。但是，`break` 之后的行未被执行。如果我们将 `break` 替换为 `return`，这种行为就会改变。

```csharp
Debug.Log("Starting");
for ( ; ; )
{
    Debug.Log("before break");
    //break;
    return;
    Debug.Log("after the break");
}
Debug.Log("Ending");
```

我们只收到一条不可达代码的警告，但我们确实在控制台窗口中得到了第三行打印。

![](img/c2d973d966e3bd0374c67db0671bafd0_202_1.png)

我们在控制台中看不到打印 "Ending"。我们将稍后详细介绍这些函数的具体用法，这为 break 提供了一个非常简短的示例：例如，我们可以使用以下代码来查看如何用特定指令停止 `while (true)`。

```csharp
int counter = 0;
while (true)
{
    counter++;
    if (counter > 10)
    {
        Debug.Log("Break!");
        break;
    }
}

