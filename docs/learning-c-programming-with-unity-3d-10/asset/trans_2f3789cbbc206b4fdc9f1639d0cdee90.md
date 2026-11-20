

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_365_0.png)

如预期，我们得到了添加的数组中找到的名称列表。在添加新函数和变量时，逐一测试它们很重要。这有助于确保你一步一个脚印地朝着正确的方向前进。现在我们可以用刚才编写的巧妙函数来替换打印函数了。

```csharp
foreach(string s in names)
{
    CreateANamedObject(PrimitiveType.Cube, s, new Vector3(0, 1, 0));
}
```

foreach 循环在某些方面的操作方式与 while 循环相同。

```csharp
float y = 1.0f;
foreach(string s in names)
{
    CreateANamedObject(PrimitiveType.Cube, s, new Vector3(0, y, 0));
    y += 1.0f;
}
```

在循环外部添加一个可以在循环内部递增的变量很简单。

```csharp
string[] names = new string[] {"MrCube", "MrsCube", "MissCube", "CubeJr"};
void Start ()
{
    float y = 1.0f;
    foreach(string s in names)
    {
        CreateANamedObject(PrimitiveType.Cube, s, new Vector3(0, y, 0));
        y += 1.0f;
    }
}
void CreateANamedObject (PrimitiveType pt, string n, Vector3 p)
{
    GameObject g = GameObject.CreatePrimitive(pt);
    g.name = n;
    g.transform.position = p;
}
```

现在还不是欣赏我们巧妙函数的时候。foreach 循环意味着我们可以向数组中添加任意数量的名称，带有名称的方块塔会变得更高。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_366_0.png)

## 6.11.6 我们学到了什么

foreach 循环在很多方面都很有用，但也有些局限。如果我们需要同时遍历多个数组，就会遇到一些困难。在某些情况下，使用常规 for 循环更容易。数组是对象列表，但它们也是带编号的。数组无处不在。请自行尝试，向函数添加更多参数，并向列表添加更多名称。我们将在第 7 章中了解如何在多维数组甚至交错数组中使用其他循环。

## 6.12 Unity 3D 执行顺序

C# 是一种命令式语言，这意味着操作是按顺序执行的，先做一件事，再做另一件事。当 Unity 3D 为带有 MonoBehaviour 组件的新 gameObject 创建实例时，每个组件在创建它的帧结束前至少会被调用五个函数。还可以调用其他渲染调用。

具体来说，Unity 3D 中的 Start() 和 Update() 函数会在每个 MonoBehaviour 中按特定顺序调用。Unity 3D 还使用其他几个函数，它们各自有特定的调用时机。

Unity 3D 调用的总共八个函数如下：

- Awake()
- OnEnable()
- Start()
- FixedUpdate()
- Update()
- LateUpdate()
- OnDisable()
- OnDestroy()

考虑到 C# 会按顺序执行语句，这个顺序应该是合理的。但是，如果在 Awake() 函数中实例化另一个类，而该类也有自己的 Awake()、OnEnable() 和 Start() 函数，会发生什么情况呢？

### 6.12.1 基本示例

首先检查 ExecutionOrder 项目；First.cs 类大致如下所示：

```csharp
using UnityEngine;
using System.Collections;
public class First : MonoBehaviour
{
    void Awake()
    {
        Debug.Log("First Awake");
    }
    void OnEnable()
    {
        Debug.Log("First OnEnable");
    }
    void Start()
    {
        Debug.Log("First Start");
    }
    void FixedUpdate()
    {
        Debug.Log("First FixedUpdate");
    }
    void Update()
    {
        Debug.Log("First Update");
    }
    void LateUpdate()
    {
        Debug.Log("First LateUpdate");
        //Destroy(this);
    }
    void OnDisable()
    {
        Debug.Log("First OnDisable");
    }
    void OnDestroy()
    {
        Debug.Log("First OnDestroy");
    }
}
```

这将打印出以下内容：

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_368_0.png)

控制台显示代码的执行顺序与我们在类中列出的顺序相同。当调用 `LateUpdate()` 函数时，我们使用 `Destroy(this);` 开始从场景中删除该类。当类开始自行删除时，它首先被禁用，然后被删除。

当创建 `MonoBehaviour` 的新实例时，它也会调用其 `Awake()`、`OnEnable()` 和 `Start()` 函数。直觉上，如果你在 `Awake()` 函数中创建一个对象，新对象可能会等到 `Awake()` 结束后才开始其 `Awake()` 函数，这似乎是合理的。但情况并非总是如此。

```csharp
void Awake ()
{
    Debug.Log("Awake Start");
    this.gameObject.AddComponent (typeof (Second)) ;
    Debug.Log("Awake Done");
}
```

假设我们创建一个名为 Second.cs 的新类，并让它也记录其 `Awake()` 和 `Start()` 函数。然后，在 `Second.cs` 类中，我们有以下代码：

```csharp
public class Second : MonoBehaviour
{
    void Awake ()
    {
        Debug.Log("Second Awake Start");
    }
    void OnEnable ()
    {
        Debug.Log("Second OnEnable Start");
    }
}
```

这将产生以下输出：

```
First Awake Start
Second Awake Start
Second OnEnable Start
First Awake Done
First OnEnable
```

在 First 类创建之前，Second 就能完成其 Awake() 并继续执行 OnEnable()，而不会被打断。First 等待 Second 完成其 Awake() 和 OnEnable() 函数后，才完成其自身的 Awake() 函数。之后，First 的 OnEnable() 才最终被调用，即使 Second 花了自己的时间来完成其 Awake() 函数。

```csharp
void Awake ()
{
    Debug.Log("Second Awake Start");
    for (int i = 0; i < 1000; i++)
    {
        Debug.Log("wait!");
    }
    Debug.Log("Other Awake Done");
}
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_369_0.png)

First.cs 类完成其 Awake() 函数，然后 Second.cs 类完成其 Awake() 函数并开始其 OnEnable()。接着 First.cs 类完成其 Awake() 并开始其 OnEnable() 函数。First 和 Second 开始它们的 Start() 函数。请注意，“First Awake Done” 直到 “Second OnEnable” 之后才出现。“Second OnEnable” 只有在打印 “Second Awake Done” 后才会打印，这表明 for 循环已经完成。当创建更多对象时，这些函数被调用的顺序就更难理清了。如果你创建了几个不同的对象，其中一些完成其 Awake()、OnEnable() 和 Start() 函数所需的时间可能更长或更短。理清所有这些需要花点时间思考。

### 6.12.2 组件执行顺序

当类作为预制体附加到 gameObject 时，类的执行会变得更加令人困惑。在场景中，将 Second 和 Third 类添加到 Main Camera 会向我们展示一些意外的结果。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_370_0.png)

一旦所有三个 MonoBehaviour 都附加到 Main Camera，我们就可以观察每个类中函数的执行顺序。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_370_1.png)

Third 的 Awake() 和 OnEnable() 在 Second 和 First 之前被调用，尽管组件在 Main Camera 上看起来已按相反顺序重新排列。但情况并非总是如此。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_371_0.png)

在上面的截图中，我们交换了 First 组件和 Second 组件。即使在组件列表中更改了它们出现的顺序，控制台的日志输出也没有任何变化。这告诉我们，对象被创建的顺序以及它们在 gameObject 组件列表中的排列顺序没有特定的顺序。但是，有一个简单的系统可以让我们手动更改执行顺序。

在 Unity 3D 中，通过 Edit → Preferences → Script Execution Order，我们可以打开一个面板，告诉 Unity 3D 如何确定类被调用时的优先级。通过单击面板右下角的 + 图标，我们可以将类添加到有序列表中。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_371_1.png)

将类添加到列表后，可以通过更改右侧框中的数字来进行任何更改。单击 – 图标将它们从列表中移除。将所有类添加到列表后，按 Apply。

