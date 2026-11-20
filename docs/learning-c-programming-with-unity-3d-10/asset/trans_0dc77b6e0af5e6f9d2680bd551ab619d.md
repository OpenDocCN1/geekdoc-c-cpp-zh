

因此，我们确实执行了 Start () 函数的第一行以及 return 之前的那一行。但是，return 之后的两行没有被执行。如果我们将 return 替换为 break，这种行为就会改变。

```
void Start ()
{
    Debug.Log("at the start");
    for (;;)
    {
        Debug.Log("before the return");
        break; /*not return!*/
        Debug.Log("after the return");
    }
    Debug.Log("at the bottom");
}
```

我们只会收到一条关于不可达代码的警告，但控制台窗口确实会打印出第三行。

在开始
UnityEngine.Debug.Log(Object)
Loops:Start () (at Assets/Loops.cs:8)
在 return 之前
UnityEngine.Debug.Log(Object)
Loops:Start () (at Assets/Loops.cs:10)
在底部
UnityEngine.Debug.Log(Object)
Loops:Start () (at Assets/Loops.cs:14)

因此，我们确实得到了 for 循环之后的那一行，但 break 语句之后 for 循环中的其余内容我们得不到。我们稍后会更详细地介绍这些函数的具体用法，这为 break 提供了一个非常简短的示例；例如，我们可以使用以下代码来查看如何用特定指令停止 while(true)。

```
void Update ()
{
    int counter = 0;
    while (true)
    {
        counter++;
        if (counter > 10)
        {
            break;
        }
    }
}
```

当我们被困在 while 循环中时，计数器会不断累加。一旦计数器大于 10，我们就会使用 break 关键字跳出 while 循环。

### 4.12.9 断点：初探

为了更好地理解这里所见内容，我们将使用 MonoDevelop 的一个非常重要的功能。使用我们在前一个 Update () 函数中输入的代码，我们有一个 while(true) 和一个在其中不断递增的 counter++。

```
// Update is called once per frame
void Update()
{
    int counter = 0;
    while (true)
    {
        counter++;
        if (counter > 10)
        {
            break;
        }
    }
}
```

数字左侧有一个狭窄的边距。该边距用于添加断点。断点是小书签，可帮助你准确查看循环内部的情况。单击包含 counter++; 的行，你会看到该行高亮显示。

在将 Example.cs 附加到主摄像机的场景中运行代码。在游戏运行期间，在 MonoDevelop 中选择 运行 → 附加到进程。此操作将打开一个对话框，列出你可能打开的 Unity 3D 游戏引擎。在大多数情况下，你只会有一个。

该按钮非常小，但它就在那里。你也可以使用菜单（运行 → 附加到进程）打开以下对话框。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_179_1.png)

在选中 Unity 3D 编辑器的情况下按下 Attach。你可能需要点击 Unity 3D 将其置于前台，以便它至少更新一次，但随后它会冻结。用程序员的行话来说，这意味着“你已命中断点。”

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_180_0.png)

你会看到 MonoDevelop 中的行现在已高亮显示，并且面板底部出现了一组新窗口。选择 Locals 面板并查看计数器。有三列：Name、Value 和 Type，它们告诉你计数器为 0，这将告诉你 counter 的值以及它是 int 类型。

按 F5 释放断点，你会看到计数递增 1。一旦代码回到断点，它就会再次停止。你所看到的是代码仅在你按 F5 键时才更新。这称为逐行执行代码。这也是 MonoDevelop 应与 Unity 3D 一起使用，而不是使用记事本之类工具的非常重要的原因。

你还可以将光标悬停在你想观察的值上。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_180_1.png)

按 F5 将显示该值随每个步骤更新。调试代码是观察代码实际运行方式的重要部分。断点、像这样的调试工具以及像 Locals 选项卡这样的调试工具在编写复杂代码时是不可或缺的。

要停止调试代码并让 Unity 3D 继续其正常工作，请按停止按钮。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_180_2.png)

按下小型停止图标将取消 MonoDevelop 与 Unity 3D 的链接，我们正在观察的信息将停止更新。Unity 3D 也将恢复正常工作状态。

### 4.12.10 我们所学的内容

for 循环是一种使用数字进行迭代的紧凑型自包含方法。while 循环可能更短，使用的参数更少，但其简单性需要更多外部变量来控制。面对不同的编程任务时，在两个循环之间做出选择可能很困难。

最终，每个循环都可以使用我们尚未介绍的各种技术来完成相同的事情。别担心；我们很快就会学到它们。不过，目前我们已经学得足够多，可以开始以不同的方式思考所学内容了。

我们学到的最后一个主要概念是断点，用于检查循环内部的情况。断点可以设置在任何位置，并且在代码运行时可以挑选并检查信息片段。

调试代码是程序员日常工作的一部分。使用允许你逐行执行代码的调试器，可以更深入地理解代码的活动内容。调试器会向你展示代码实际在做什么。

## 4.13 作用域，再次

作用域在第 4.8 节中已稍作探讨，但仍有部分需要解释。我们知道，有些变量仅存在于其声明所在的作用域中。其他变量最终会显示在 Unity 3D 属性编辑器中。这一点并未解释一个类如何通过变量与另一个类通信，甚至是否可能实现此操作。

### 4.13.1 可见性或可访问性

通常，变量和类定义被视为私有。这通常是默认的，如果你不告诉 C# 否则，它会假设你希望每个变量都是私有信息。

```
private
public
protected
internal
```

只有四个关键字用于更改变量的可访问性。每个关键字都有其特定用途和存在理由。目前，我们将更深入地探讨前两个关键字。关键字 private 和 public 是更改变量可访问性的两种最简单易懂的方式。

当我们希望 bool 在 Unity 3D 的 Inspector 面板中显示时，我们之前使用过 public。

```
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour
{
    public bool SomeBool;
    void Start ()
    {
        SomeBool = true;
    }
}
```

在这个 Example.cs 的开头，我们有一个公共 bool SomeBool。因为默认是私有，我们可以通过简单地删除 public 关键字来隐藏它。同时，我们可以通过添加 private 关键字来非常明确地隐藏这个 bool。

```
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour
{
    private bool SomeBool; //hidden
    bool AnotherBool; //also hidden
    void Start ()
    {
        SomeBool = true;
    }
}
```

对编辑器来说，SomeBool 和 AnotherBool 之间没有真正的区别。当我们稍后研究继承时，区别会显现出来。了解可以同时位于类和变量语句之前的其他关键字非常重要。

### 4.13.1.1 基本示例

为了更好地观察变量的作用域，我们将使用一个与之前不同的作用域项目。这次，我们将从 MoreScope 项目开始。在这个项目中，我们有一个场景文件，其中主摄像机添加了 MoreScope 组件。在同一场景中的一个立方体上，我们添加了另一个名为 OtherScope 的脚本组件。

事情变得有趣了。从摄像机，我们可以看到 OtherScope 类。这一点体现在 MonoDevelop 允许我们在输入时访问 OtherScope 类。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_182_0.png)

当我们开始输入 Other 时，类 OtherScope 会出现在自动补全弹出窗口中。这告诉我们存在可访问的对象，我们可以从一个类访问另一个类。这被称为全局作用域。

### 4.13.2 全局作用域

在 Unity 3D 中创建每个类时，C# 用于向项目的全局作用域添加内容。这意味着在整个项目中，每个类都能看到其他每个类。这也意味着我们不能有两个同名的类文件。如果我们设法创建两个同名的脚本，将会出现以下错误。

```
Assets/OtherScripts/OtherScope.cs(4,14): error CS0101: The namespace 'global::' already contains a definition for 'OtherScope'
```

