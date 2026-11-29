

```
//print (myName);
```

- 将以下代码添加到方法 Start 中，位于该函数的右括号之前。

```
int localVariable = 3;
print("local variable: " +localVariable);
```

通过第一条语句，我们声明了一个仅应在本地使用的变量，也就是说，仅在方法 Start 中。然后我们打印该变量的值，并显示一条包含字符串 "local variable" 的消息，后面将跟随（或追加）变量 localVariable 的值；在我们的例子中，这将显示 "local variable: 3"。

- 检查你编写的代码并确保其正确（例如，每行末尾的分号）。

- 保存你的脚本。

- 切换回 Unity 并运行场景。

- 当我们运行场景时，Console 窗口应如下所示：

![](img/1505e1cd164d9e83b2232566fbbd627b_90_0.png)

图 2-9：在 Console 窗口中显示局部变量

- 我们可以看到来自 Start 方法的第一条消息，以及我们刚刚创建的第二条消息。然后显示来自 Update 方法的消息（此阶段显示 55 次）。

- 现在，仅为了演示变量作用域的重要性，我们将故意制造一个错误；我们将尝试在方法 Start 之外使用变量 myVariable（它是一个局部变量），而该变量最初是在 Start 方法中声明的。如你所料，这应该会触发一个错误。

- 切换回 Mono Develop。

- 在方法 Update 中输入或复制粘贴以下代码。

```
print("local variable: " +localVariable);
```

- 保存你的脚本（CTRL + S）。

- 切换回 Unity。在尝试运行场景之前，你会注意到 Console 窗口中出现以下错误。

![](img/1505e1cd164d9e83b2232566fbbd627b_91_0.png)

图 2-10：故意生成错误

通过显示此消息，Unity 告诉我们，它不认识在使用该变量的上下文中的变量 localVariable。这是因为它是在 Start 方法中局部声明的，然后在该方法之外使用。因此，在编写游戏代码时，如果看到类似消息，请始终检查变量的作用域。这应该能让你免去一些麻烦。:-)

- 切换回你的代码编辑器，注释或删除我们刚刚在 Update 方法中创建的那一行。

```
//print("local variable " + localVariable);
```

在 C# 中，你可以通过在行首添加 // 来注释一行代码。这意味着该代码将成为脚本的一部分，但不会被执行。

## 创建一个简单的计数器

让我们创建一个简单的计数器来练习声明和赋值给变量。这个计时器将从 0 开始计数，并使用一个变量，其值会随时间增加（即，每帧）。

- 按 ALT + Tab（Mac 用户为 CMD + Tab）切换回 Unity。

在开发过程中，你需要多次在 Unity 和 Mono Develop（或其他代码编辑器）之间切换，你可以使用这个快捷键来完成，这能节省大量时间。想象一下每天节省三秒钟，节省 300 次！因此，按 ALT + Tab（Mac 电脑上为 APPLE + Tab）可以切换回上一个窗口（或你正在使用的应用程序）。按住 ALT 键不放，然后连续多次按 Tab 键，你可以查看并选择计算机上当前运行的应用程序。

- 在我们的类（即 MyFirstScript）顶部添加以下行来声明我们的计数器（就在 myName 的声明之后）。

```
private int counter;
```

- 然后，通过在 Start 方法中添加以下代码将变量 counter 初始化为零。

```
counter = 0;
```

请注意，目前这仅在 **Start** 方法中完成，因此只执行一次（即，在场景开始时）。如果我们改为将此代码添加到 **Update** 方法中，则该变量会在每一帧（持续地）初始化为 0，而现在我们不希望这样。

- 最后，在 **Update** 方法末尾添加以下代码，以便每一帧（即每次刷新屏幕时）将变量 **counter** 的当前值加一并显示其值。

```
counter = counter + 1;
print ("counter="+counter);
```

- 完成这些修改后，代码应如下所示：

```
using UnityEngine;
using System.Collections;

public class MyFirstScript : MonoBehaviour
{
    // Use this for initialization
    private int number;
    private string myName;
    private int counter;

    void Start ()
    {
        number = 1;
        myName = "Patrick";
        print("Hello " + myName + "Your number is " +number);

        int localVariable = 3;
        print("local variable: "+localVariable);
        counter = 0;
    }

    // Update is called once per frame
    void Update ()
    {
        counter = counter + 1;
        print ("counter="+counter);
    }
}
```

- 切换回 Unity（ALT + TAB）。

- 查看 Console 窗口；它不应显示任何错误（即，前提是你已注释或删除我们为了故意生成错误而创建的代码）。

- 运行场景（CTRL + P），查看 Console 窗口，你应该能看到计数器的值被显示并且在增加。

> 你可能会注意到，即使你在 Console 窗口中按下 Collapse 选项，消息也不会折叠，并且仍然会充斥 Console 窗口。这是因为 Collapse 选项仅在完全相同的消息显示多次时才起作用；然而，在我们的例子中，消息每一帧都不同，因为计数器的值每次都不同（例如，"counter=1"、"counter=2" 等等）。

到此阶段，我们了解了局部变量和全局变量，因此让我们来探讨方法并创建我们的第一个方法。

## 创建你的第一个方法

那么，什么是方法？方法（即我们过去在 JavaScript 中称之为函数的东西）通常用于在游戏主体之外执行任务。我通常将函数比作朋友或同事，你会委婉地请他们为你执行一项任务。在许多情况下，你会调用他们，他们会执行任务。有时，他们需要某些特定信息来执行任务（例如，一个号码以便能代表你给某人打电话）；其他时候，他们会回电给你，提供他们找到的信息，但在其他情况下，这可能不是必须的，他们会执行任务而之后不再与你联系。

因此，方法本质上有三种类型：

- 仅执行操作且无参数的方法。
- 带参数执行操作的方法。
- 执行操作（带或不带参数）并返回结果的方法。

## 声明方法

如果你之前用 JavaScript 编写过代码，函数是使用关键字 function 声明的；然而，在 C# 中，方法声明通常需要一个访问修饰符、返回的数据类型以及传递给该函数的参数类型。

声明方法的语法如下：

- 访问修饰符（例如，private、public 或 protected）。
- 方法返回的数据类型（例如，float、string 或 bool）。
- 方法的名称。
- 开圆括号。
- 参数的类型及其名称。
- 闭圆括号。
- 此方法执行的任何操作（即语句）将添加在花括号内，后跟分号。

在接下来的章节中，我们将看到方法声明的示例。

## 不返回值且不接受任何参数的方法

在这种情况下，方法不带参数调用；然后它将执行一个操作。这是方法的最简单形式。语法如下：访问修饰符，关键字 void，后跟函数名，后跟开圆括号和闭圆括号，后跟开花括号和闭花括号。此函数执行的任何操作（即语句）将添加在花括号内，后跟分号。

```
public void theNameOfyourMethod()
{
}
```

关键字 void 表示该方法不返回任何数据。

因此，要创建我们的第一个方法，我们可以在脚本末尾（即最后一个闭花括号之前）键入以下内容：

```
public void myFirstMethod()
{
    print ("Hello World");
}
```

调用时，此方法将把消息“Hello World”打印到 Console 窗口。

到此阶段，我们刚刚定义了方法 myFirstMethod；换句话说，我们指定了该方法被调用时应该做什么。因此，一旦方法被定义，我们就可以使用语法 nameOfTheMethod() 来调用它；例如，要从脚本中的任何其他方法调用 myFirstMethod，我们可以在 Start 方法末尾编写以下语句：

```
myFirstMethod();
```

为了使此消息在 Console 窗口中突出显示，我们可以注释 Start 方法中所有其他 print 语句，使你的脚本代码如下所示（更改部分以粗体突出显示）：

