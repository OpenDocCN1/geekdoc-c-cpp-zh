

ExecutionOrderFirst.cs 类完成其 Awake() 函数，然后 ExecutionOrderSecond.cs 类完成其 Awake() 函数并启动其 OnEnable()。之后，ExecutionOrderFirst 完成其 Awake() 并启动其 OnEnable() 函数。First 和 Second 开始它们的 Start() 函数。请注意，“First Awake Done” 在 “Second OnEnable” 之后才出现。只有在打印 “Second Awake Done” 后才会打印 “Second OnEnable”，这表明 for 循环已完成。

当创建更多对象时，这些函数被调用的顺序变得更难理清。如果你创建了多个不同的对象，其中一些完成其 Awake()、OnEnable() 和 Start() 函数可能需要更长或更短的时间。理清所有这些需要花点时间思考。

### 6.12.2.2 组件执行顺序

当类作为预制体附加到 gameObject 上时，类的执行会变得有点令人困惑。在场景中，将 Second 和 Third 类添加到主摄像机会显示一些意外的结果。

![](img/c2d973d966e3bd0374c67db0671bafd0_374_0.png)

一旦所有三个 MonoBehaviour 都附加到主摄像机上，我们就可以观察每个类中函数的执行顺序。

![](img/c2d973d966e3bd0374c67db0671bafd0_374_1.png)

即使组件在附加的游戏对象上看起来已被反向重新排序，Third 的 Awake() 和 OnEnable() 仍会在 Second 和 First 之前被调用。然而，情况并非总是如此。

![](img/c2d973d966e3bd0374c67db0671bafd0_375_0.png)

在上面的截图中，我们交换了 First 组件和 Second 组件。即使在组件列表中更改了它们出现的顺序，控制台的日志输出也没有任何变化。这告诉我们，对象的创建顺序以及它们在 gameObject 组件列表中的排列没有特定顺序。然而，有一个简单的系统可以让我们手动更改执行顺序。在项目资产目录中选择 ExecutionOrderFirst.cs 文件。右上角有一个标记为“执行顺序...”的按钮。

![](img/c2d973d966e3bd0374c67db0671bafd0_375_1.png)

将类添加到列表后，可以通过更改右侧框中的数字进行任何更改。单击 — 图标可将其从列表中移除。将所有类添加到列表后，按应用。

![](img/c2d973d966e3bd0374c67db0671bafd0_375_2.png)

一旦脚本添加到此列表中，就保证会按此顺序调用，忽略它们在添加到的 gameObject 的组件列表中的排列方式。以任何顺序将组件附加到主摄像机并运行场景，始终会产生以下输出：

![](img/c2d973d966e3bd0374c67db0671bafd0_376_0.png)

设置脚本顺序后，控制台会显示更符合预期的结果。你可以使用一个名为 GameController.cs 的类，它作为更新的中央分发器。这将是一个单体更新系统，其他每个类都在等待其更新。

目前，重要的是我们要观察函数的运作方式，以及如何最好地利用这些行为来为我们服务。通过观察，我们知道可以控制每个函数的调用时间。

## 6.13 再论继承

在本章中，我们探讨了如何管理多个类之间的执行顺序。对于简单的项目，此执行顺序系统应该足够。然而，当你不从 MonoBehaviour 继承时，此管理系统将不再有效。

一旦进入不继承自 MonoBehaviour 的更复杂系统，我们将构建自己的系统来管理执行顺序。有一些系统允许你更好地控制调用哪些函数以及何时调用，但在达到那一步之前，我们还需要学习一些其他内容。

当你从 MonoBehaviour 继承时，Unity 3D 对你的类有许多不同的要求。如果你包含一个 `Update()` 函数，它将在每一帧自动调用。然而，当场景中运行太多类上的太多 `Update()` 函数时，Unity 的帧率可能会受到影响。

一旦游戏开始运行，生物和角色不断生成和死亡，就不可能知道每个函数何时以及以什么顺序执行。场景中的每个对象都应该能够独立运行。如果一个对象依赖于一个变量，该变量的值需要在使用前更新，那么你可能会读取到过时数据的问题。

关键区别在于，子类可以根据这些行为决定发生什么。收集的数据可以以任何方式使用。子类继承其父类的函数。当子类的函数执行时，它的操作方式与父类相同。让子类的函数与继承的函数版本表现不同，可能会更有趣。

### 6.13.1 函数重写

函数声明中 public 关键字后面的 override 关键字告诉子类版本的函数清除旧行为并实现新版本。我们已经看到当成员函数被另一个类使用时是如何工作的。现在我们将看到如何影响继承函数的操作。

#### 6.13.1.1 基本示例

再次回到第 6 章 Unity 项目中的 InheritanceAgain_Scene 里的父子关系。我们在 ParentClass 中找到以下代码：

```csharp
public class ParentClass
{
    public void ParentFunction()
    {
        Debug.Log("Parent Says Hello.");
        FunctionA();
        FunctionB();
    }

    public void FunctionA()
    {
        Debug.Log("Parent Function A Says Hello.");
    }

    public void FunctionB()
    {
        Debug.Log("Parent Function B Says Hello.");
    }
}
```

当在 InheritanceAgain_Scene 中 InheritanceAgain 脚本的 Start() 函数中调用 ParentFunction() 时，控制台将产生预期的“Parent says Hello.”，接着是“Parent Function A says Hello.”，然后是“Parent Function B says Hello.”。

ChildClass 基于 ParentClass，我们有机会通过添加代码层来进行修改。要查看此修改，我们需要在 ChildClass 中重用 ParentClass 类的代码。ParentFunction() 从子类的 ChildFunction() 中调用。

```csharp
public class ChildClass : ParentClass
{
    public void ChildFunction()
    {
        ParentFunction();
    }
}
```

运行此代码将在控制台中产生与父类相同的输出。目前，没有进行函数重写。如果我们打算继承一个函数并对其进行修改，应该通过在计划重写的函数中添加 virtual 关键字，使父类允许函数被重写。

```csharp
public virtual void FunctionA()
{
    Debug.Log("Parent Function A Says Hello.");
}
```

在 public 声明之后、返回数据类型之前添加 virtual 关键字，我们可以告诉该函数允许被任何继承其函数的类重写。回到 ChildClass，我们有选择重写该虚函数的选项。

```csharp
public override void FunctionA()
{
    base.FunctionA();
    Debug.Log("Child's Addition to Function A.");
}
```

这为 FunctionA() 添加了一条指令。正如你所料，控制台的输出有了新增内容。子类将向控制台发送新数据，应显示为：

![](img/c2d973d966e3bd0374c67db0671bafd0_378_0.png)

如果没有 override 和 virtual 关键字，我们会得到以下警告：

![](img/c2d973d966e3bd0374c67db0671bafd0_378_1.png)

我们可以在 ChildClass 的 FunctionB() 中看到这一点，并观察结果输出。在 ChildClass 中，我们将添加 new 关键字。然而，输出将保持不变，仿佛正在使用父类的 FunctionB() 版本。这是因为 ChildClass 中的 FunctionB() 是一个新函数，而不是被 ParentFunction() 使用的那个。

```csharp
public new void FunctionB()
{
    Debug.Log("Child's New FunctionB? I'm too new and not called from anywhere.");
}
```

为了更详细地解释调用 ParentFunction() 时发生了什么。

