

在这里，我在 Assets 中创建了另一个名为 OtherScripts 的目录。在这个目录中，我添加了另一个 OtherScope.cs 文件，这意味着在整个项目中，有两个 OtherScope 类。每当创建新文件时，它们都会被添加到全局命名空间中。这类似于在类中定义两个同名变量时会发生的情况。更改其中一个类的名称即可解决问题。

回到教程开头的 MoreScope 类，我们添加了一个 OtherScope other; 变量。接下来，我们想要给 other 中的变量赋值。在游戏场景中，在运行游戏前将 OtherScope.cs 类分配给一个新的 Cube GameObject。在 MoreScope 的 Start() 函数中，使用以下语句。

```
OtherScope other;

void Start () {
    other = (OtherScope)GameObject.FindObjectOfType (typeof (OtherScope));
    Debug.Log(other.gameObject.name);
}
```

Unity 的 GameObject 类有一个名为 FindObjectOfType() 的函数，它会搜索场景中任何我们请求类型的对象。赋值给 other 后的下一条语句是 Debug.Log(other.gameObject.name)，它会在 Console 面板中打印组件所附加的 gameObject 的名称。运行游戏时，我们得到以下输出。

```
Cube
UnityEngine.Debug:Log(Object)
MoreScope.Start () (at Assets/MoreScope.cs:11)
```

此输出表明我们已正确找到并将变量 other 分配给场景中立方体对象附加的组件。现在让我们添加一些有意义的变量。

```
using UnityEngine;
using System.Collections;

public class OtherScope : MonoBehaviour
{
    public float Size;
    Vector3 mScale;
    //Use this for initialization
    void Start ()
    {
    }

    //Update is called once per frame
    void Update ()
    {
    }
}
```

在 OtherScope 类中，我们将创建两个变量：一个名为 Size 的 public float 和一个名为 mScale 的 Vector3。程序员通常使用 "m" 表示法作为 "my" 的缩写。因此 "mScale" 指的是 "myScale"。在 OtherScope 类的 Update() 函数中，我们将添加以下语句：

```
//Update is called once per frame
void Update ()
{
    mScale = new Vector3(Size, Size, Size);
    gameObject.transform.localScale = mScale;
}
```

这将把立方体对象的 transform.localScale 设置为公共 Size 变量在 x、y 和 z 轴上的值。在附加到 Camera 的 MoreScope 类中，我们将添加一个名为 otherScale 的新公共变量。

```
//Update is called once per frame
public float otherScale;
void Update ()
{
    other.Size = otherScale;
}
```

附加到 Main Camera 的 MoreScope 类中的 Update() 函数应如上述代码所示。因为 OtherScope 类中的 Size 变量已设为 public，现在可以通过点运算符访问。运行场景时，立方体的大小由分配给 Main Camera 的 otherScale 变量控制。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_184_0.png)

选中 Main Camera 后，你可以在 Inspector 面板中拖动已暴露的 otherScale 变量。此操作会直接影响场景中立方体的大小。尽管两个对象之间没有可见的连接，但它们的变量已通过全局连接相互连接。

访问变量并不是类操纵另一个类的唯一方式。如果函数已设为 public，也可以被另一个类访问。

关键在于 MoreScope 和 OtherScope 可以相互看到。一旦它们能够相互看到，如果变量设为 public，则一个类内部的变量可以被另一个类访问。是否可以声明全局可访问的变量呢？

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_185_0.png)

我们可以尝试将变量放在类之外。这可能会使任何想要访问它的类都能看到它。不幸的是，这行不通。然而，这并不意味着没有系统可以使变量全局可访问。不过，我们暂时只能到此为止。允许全局可访问变量的系统需要经过一些步骤才能完全理解，所以我们很快就会讲到这些内容。

### 4.13.3 我们学到了什么

定义公共变量允许对象间通信，这是面向对象编程背后的原则之一。这使对象能够以多种独特的方式相互通信。作用域与面向对象编程相关。变量作用域与面向对象编程相关。通过定义和维护作用域，你可以更好地控制其他对象被允许如何通信。

与程序员团队合作时，让所有人了解你的代码行为非常重要。你应该通过变量的定义方式，传达哪些类中的变量允许被修改。将变量设为 public 会告知所有人，这些是允许被更改的变量。

通过保护变量，你可以告诉其他人哪些变量不允许触碰。在测试并决定哪些内容需要设为 public 时，通常将内容保留为 public 比较简单。一旦你区分了哪些可以更改、哪些不可以更改，最好隐藏不应被外部对象更改的变量。

## 4.14 警告与错误

在 C# 早期我们会遇到两种基本情况：首先是错误，然后是众多警告。编译时错误会阻止所有类编译。因为一个类可以查看并与另一个类交互，我们需要确保每个类都没有错误，然后代码才能编译。

这些编译时错误大多源于拼写错误，或试图对词法分析器无法解释的代码进行操作。这些错误大多涉及语法或类型转换错误，会阻止其余代码正常工作，因此最好在继续之前先修复这些错误。

同时，我们会收到许多警告。其中一些警告可以被认为相对无害。如果你声明了一个变量，但既没有给它赋值也没有以任何方式使用它，词法分析器就会认为你在浪费变量资源。这会产生一个简单的未使用变量警告。

在某些情况下，代码仍然可以编译，但会出现一些次要警告。警告通常会告知我们要么写了未使用的代码，要么可能做了某些意外的事情。带有少量警告的代码不会停止编译过程，但会让我们知道我们做了一些在 Unity 3D 中未必能正常工作的事情。

### 4.14.1 警告

最常见的警告是提醒你注意未使用的变量声明。MonoDevelop IDE 非常擅长读取你的代码并解释其用法。像下面这样的函数会产生一个警告：

```
void MyFunction()
{
    int j = 0;
}
```

这只是说明 j 未被使用，这是事实。没有任何东西在使用它，所以它真的有必要吗？通常，在编写代码时，你会收集并准备稍后使用的数据。这样做时，我们可能会忘记自己创建了一些可能有用但从未使用过的数据。

在这种情况下，我们稍后可能会用到它，因此有时将其注释掉很有用。

```
void MyFunction()
{
    //int j = 0;
}
```

这样做既保留了变量以备需要时使用，又消除了警告。大多数警告不会导致任何严重问题。

### 4.14.2 错误

最常见的错误之一发生在处理缺失变量或错误类型时。当我们刚开始编写自己的函数，还不习惯使用不同的数据类型或不知道它们如何交互时，这类错误经常出现。

```
float f = 1.0;
```

这是一条常见的语句，会产生以下错误：

> Assets/Errors.cs (32,23): 错误 CS0664: 类型 double 的文本无法隐式转换为类型 ‘float’。添加后缀 ‘f’ 以创建此类型的文本

错误消息中包含了修复方法。消息中包含“Add suffix ‘f’ to create a literal of this type”，这意味着我们需要执行以下操作。

```
float f = 1.0f;
```

这修复了错误。许多错误消息会提供关于发生了什么以及如何修复错误的线索。这些错误中的许多在游戏运行前就会出现。这些被称为编译时错误。在游戏运行期间出现的错误称为运行时错误。

运行时错误更难追踪。通常，这需要一次调试会话来找出错误发生的位置和原因。

### 4.14.3 理解调试器

编写可正常工作的代码本身就已经很困难了。为了确保代码正常工作，通常更容易让代码具有可读性。为了理解代码的工作原理，我们通常需要添加额外的语句，以便更轻松地进行调试。

首先，我们将从 DebuggingCode 项目开始。我们还没有介绍在一行中声明多个变量；这是因为这是不良实践，但并不违法。

