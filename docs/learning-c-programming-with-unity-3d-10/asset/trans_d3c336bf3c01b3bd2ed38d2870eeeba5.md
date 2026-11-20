

你以为已经掌握了一门编程语言，另一个版本发布了，你需要学习更多功能。

除了学习一门语言之外，大多数公司最终都会布置一项涉及学习另一种编程语言的任务。在现代环境中，你很可能需要在工作中学习一些编程语言。这可能涉及了解诸如 Scala 或 PHP 之类的语言，又是一种你必须学习的编程语言。

学习更多编程语言并没有你想象中那么令人生畏。一旦你掌握了一门语言，学习另一门就会容易得多。关键字 var 在许多其他编程语言中以完全相同的上下文使用。它是用于存储变量的关键字。在 C# 中，我们看到 var v = "things";，这与 JavaScript 中的 var v = "things"; 类似。

迄今为止，本书中涵盖的原则足够通用，以至于几乎每种其他编程语言都有类似的概念。几乎所有语言都有条件和运算符。大多数语言也以相同的方式使用标记和空白。

## 6.3 伪代码

从实际意义上讲，你可以做任何你决心要做的事情。

现在正是时候开始尝试像程序员一样思考了。掌握了函数、逻辑和循环，我们就可以开始用 Unity 3D 做一些更有趣的事情了。为此，我们将了解更多关于 Unity 3D 提供的可用函数的信息。

只要给你时间，你玩过的游戏中几乎没有任何实现的功能是你也做不到的。使用 Unity 3D 完成的一切，你也都能做到。要创建游戏对象，他们使用的函数与我们在第 5 章中使用的相同。

程序员从任务开始。本章中，我们将使用键盘移动立方体。因此，我们将做两件事：首先，我们需要弄清楚如何读取键盘，然后需要更改立方体的位置。

### 6.3.1 仔细思考

一个常见的练习是编写伪代码，或者至少思考代码会是什么样子。我们需要一个用于读取键盘输入、处理键盘输入，然后移动立方体的部分。这将在每一帧发生，因此我们需要将其放在 Update() 函数中。

我们至少需要四个输入：前进、后退、左和右。Unity 3D 是一个 3D 引擎，因此我们将使用 x 表示左右，z 表示前后。这可能如下所示。

```
bool moveForward
bool moveBackward
bool moveLeft
bool moveRight
```

然而，我们需要以某种方式通过键盘输入命令来设置这些值，这可能如下所示。

```
moveForward = keyboard input w
moveBackward = keyboard input s
moveLeft = keyboard input a
moveRight = keyboard input d
```

到目前为止，一切都说得通。我们需要移动立方体，这涉及 Vector3，因为所有具有位置的东西都使用 transform.position 来跟踪其位置。因此，我们应该将 transform.position 设置为 Vector3。我们应该有一个初始位置。

```
Vector3 updatedPosition = starting position
```

我们应该有一个起始位置，因此当我们开始时 `Vector3` 不会被初始化为 0, 0, 0。我们可能希望从场景原点以外的关卡某个位置开始。然而，我们需要移动到我们正在修改的 `Vector3`。

```
Transform.position = updatedPosition
```

现在我们应该考虑在按下键时修改 `updatedPosition`。因此，类似下面的内容应该有效：

```
If moveForward updatedPosition.z = updatedPosition.z + 0.1
If moveBackward updatedPosition.z = updatedPosition.z - 0.1
If moveLeft updatedPosition.x = updatedPosition.x - 0.1
If moveRight updatedPosition.x = updatedPosition.x + 0.1
```

我们之前在变量之前设置过位置，这相当容易。因此，我们需要弄清楚的唯一事情是键盘输入。

### 6.3.2 类成员

当你在 C# 代码顶部添加 using `UnityEngine` 时，Unity 3D 提供的类将变得可访问。该库中包含的所有类都有你可以直接在自己的代码中使用的名称。这包括 `Input`，`Input` 的所有成员都已导入到你的代码中。

#### 6.3.2.1 基本示例

让我们先创建一个包含一些函数的新类。我们之前通过在 Project 面板中创建新 C# 类来做过这件事。这可以在存储库的 PseudoCode 项目中找到。

```
using UnityEngine;
using System.Collections;
public class Members
{
    public void FirstFunction ()
    {
        print("First function");
    }
}
```

创建一个名为 Members.cs 的新类，因为我们将使用 Members 类的成员。然后我们将添加带有基本 print("First Function") 的 public void FirstFunction()，以便在使用时向 Console 面板打印。

构成类的内容分为两类：数据成员和函数成员。正如你所想象的，函数成员是执行并对数据运行逻辑的代码行。数据成员是类中可访问的变量。

在我们一直大量使用的 Example 类中，我们将向 Start() 函数添加以下行：

```
//Use this for initialization
void Start ()
{
    Members m = new Members();
}
```

这创建了所谓的实例。我们将 m 赋值为 Members 类的新副本或实例。关键字 new 用于创建新实例。Members(); 用于告诉 new 关键字我们正在使用哪个类。看起来我们正在将类用作函数，在某种程度上我们确实如此，但我们将把这些细节留到 6.3.3.1 节。

m 变量是 Members 类的一个实例，现在是我们可以在函数中使用的东西。当我们使用 m 时，可以访问其成员。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_303_0.png)

输入“m.”，MonoDevelop 中将出现一个新弹出窗口，显示 m 可以执行的操作列表。FirstFunction 以及其他一些项目在列表中。这些其他项目是 Object 能够执行的操作。访问类中的不同函数只是使用点运算器的问题。

```
void Start ()
{
    Members m = new Members();
    m.FirstFunction();
}
```

通过添加 FirstFunction(); 来完成 m.。当脚本附加到场景中的立方体或其他对象上运行时，将产生以下 Console 输出。不过，对象及其成员有许多用途，但从这一个示例中可能不清楚。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_303_1.png)

#### 6.3.2.2 像程序员一样思考

一窥程序员的思维过程，会发现一种逐步评估情况并为每个步骤找到解决方案的过程。在这种情况下，逻辑居于主导地位，因为程序员不仅需要调查他或她必须使用的每个函数，还需要在编写代码时理清思维过程。

直觉和演绎是编程的重要组成部分。程序员需要猜测他或她应该寻找什么样的函数。每遇到一个新的开发环境，程序员都需要学习软件的应用程序编程接口，即你（程序员）与你正在使用的应用程序（本例中为 Unity 3D）之间的接口。

此时，我们有一些基本工具可以为我们的游戏场景做一些有趣的事情。但是，要制作游戏，我们将读取键盘、鼠标以及玩家可能想要使用的任何其他输入设备。一个合适的起点是在 MonoDevelop 的 Solution Explorer 中查找单词“input”。

深入 UnityEngine.dll 并展开 UnityEngine 库。你应该会发现一个看起来非常有前途的 Input 类。从此，我们可以开始在 input 中寻找对我们有用的函数。此时，我应该提到程序员似乎都使用一套独特的词汇。“Get”和“Set”这两个词通常被程序员用于获取和设置值。为了获取键盘命令，我们应该寻找一个为我们获取东西的函数。我们可以在 Input 中的众多函数中找到“GetKey”。

