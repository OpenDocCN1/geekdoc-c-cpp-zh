

点击行号列中的小方框会将注释折叠为单行。此功能在大多数用于编写 C# 的现代 IDE 中都有。当你重写大段代码时，此功能也很方便，因为它减少了任何干扰。

```csharp
void FunctionsCanFold()
{
    int someInt = 0;
    while( someInt < /*10*/ 100)
    {
        someInt++;
    }
}
```

我们可以将许多代码块折叠为单行。如果你查看 Update() 函数后面的行号，你会看到数字从 79 跳到 93。这种折叠过程隐藏了三行代码；此外，当你需要查看两个可能之间有大量代码的不同函数时，此功能尤其方便。

```csharp
void FunctionsCanFold()...
/* clicking on the (+) in the left margin next
 * to the function above will turn the function into
 * void FunctionsCanFold()[...]
 */
```

这也适用于任何左花括号 { 后面紧跟右花括号 } 的情况。这会将 for 语句折叠为更紧凑的形式，因此我们不必查看它在做什么。这使我们能够专注于我们最感兴趣的代码块。

一种特殊的注释类型是区域。它使用 # 字符后跟单词 region 来创建可折叠的文本区域。区域开始后面的单词表示可折叠文本区域的起始点。

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
class SomeClass
{
    int SomeClassesInt = 1;
}
#endregion
```

区域的结束由 #endregion 指示，以关闭可折叠文本区域。当区域被折叠时，第一行文本仍然可见，以识别折叠区域的内容。

![](img/c2d973d966e3bd0374c67db0671bafd0_130_0.png)

区域中也可以包含其他区域。当你将光标停留在区域的开始或结束处之一时，Visual Studio 将帮助突出显示区域层次结构。

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
#region Sub Section in the area
class SomeClass
{
    int SomeClassesInt = 1;
}
#endregion
#endregion
```

通过添加区域，大型 C# 文件可以更容易导航。这些区域旨在帮助折叠函数或变量组，以使同一文件的其他部分更易于阅读。要专注于较小的代码部分，创建区域来隐藏你不太感兴趣的部分通常很有用。

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
#region Sub Section in the area
#endregion
```

通常，区域会设置在类中执行特定功能的部分周围。这为工程师提供了一种巧妙而优雅的方式来帮助组织代码。在某种程度上，优秀程序员模糊的组织技能是通过注释、区域和函数分组来体现的。

本书的代码示例使用区域来划分每章的代码部分。

## 3.15.3 摘要注释

```csharp
/// <summary>
/// A Vector3 function of my own!
/// </summary>
/// <param name="v1"></param>
/// <param name="v2"></param>
/// <param name="v3"></param>
private void Vector3(float v1, float v2, float v3)
{
    //?
    /* uncomment the ? above to see the error
    * produced in the book.
    */
}
```

如果你在函数上方输入三个斜杠 (///)，Visual Studio 将自动添加摘要注释。与其他注释一样，摘要注释也可折叠。Visual Studio 还识别多种不同形式的注释标记。

![](img/c2d973d966e3bd0374c67db0671bafd0_132_0.png)

当你添加一个 < 时，上述自动代码完成弹出对话框将出现。你可以添加描述示例或其他标记。Visual Studio 的这一功能表明注释在编写良好的源文件中有多么重要。注释和注释标记有许多不同的选项。为了避免在本书余下部分中写关于注释的内容，我将让你自己尝试注释标记。它们很重要，但对于学习 C# 如何工作来说并非必不可少。

## 3.15.4 在代码中导航

![](img/c2d973d966e3bd0374c67db0671bafd0_132_1.png)

在源文件中导航也有巧妙的方法。在 Visual Studio 面板顶部有一个方便的下拉菜单，其中列出了类中的每个函数。你还会注意到每个列表旁边有一个图标。

在 void MyPublicMethod() 函数前添加 public 关键字，锁图标将消失。这表明 CleverComments() 函数是公共的。选择该项会将光标跳转到函数开头。在处理可能包含许多不同函数的大型源文件时，这尤其方便。

![](img/c2d973d966e3bd0374c67db0671bafd0_132_2.png)

## 3.15.5 我们学到了什么

注释是任何优秀源文件的必要组成部分。可用的在线工具将解析你的源文件，查找摘要注释，并生成记录你代码的整个网站。有组织的代码和注释是你代码风格的一部分。你的代码越有条理，它就越易读。

```csharp
public class Comments
{
    Chapter 3.15 Comments
    Chapter 3.15.1 LineNumbers
    Chapter 3.15.2 Code Folding
    Chapter 3.15.3 Summary Comments
    Chapter 3.15.4 Navigating in Code
}
```

当你写了几十个不同的 C# 文件后，你会发现几个月前写的代码可能看起来很陌生。当我打开几个月前的文件时，我常常会问自己：“我写这段代码时在想什么？”

在这种情况下，我希望自己写了详细的注释，至少留下一些线索，说明导致所写代码的情况；然而，通常我没有，我需要阅读其余代码来了解当时的情况。

是时候回到 Unity 3D 并开始编写比注释更有趣的东西了。我们在本章花了大量时间编写计算机忽略的内容。是时候开始编写重要的代码了。

## 3.16 升级：进入基础

到目前为止，我们已经了解了构成 C# 的组件。我们应该能够查看代码并识别不同的标记以及它们大致的作用。; 是结束代码语句的分隔符标记。同样，我们应该理解 : 和 ; 在代码中有不同的作用，不能互换使用。

变量有类型，该类型决定了变量的使用方式。我们还应该知道，不同类型在没有显式转换的情况下无法相互作用。在不同类型之间转换可能导致数据丢失，因此这样做时应当小心。

当我们查看一个语句时，应该能够识别出语句由哪些不同的标记组成。在像 `int a = 6;` 这样的语句中，我们应该能够看到我们正在使用五个不同的标记。

不同标记的用途可能不清楚，但随着我们继续，这些信息将被介绍。学习编程语言与学习任何其他语言一样复杂。就像任何语言都有语法和词汇一样，C# 也有语法、关键字和结构。

### 3.16.1 Git 修订历史

使用 Git 保存文件历史记录是其主要优势。每次提交和推送时，你都会为提交中更新的文件创建一个新的检查点。更改不需要包含提交中受影响的每个文件。

打开 Git Bash 后，你可以浏览每个文件的历史记录。可以使用以下命令查看 README.md 文件的修订版本：

```
git log README.md
```

该命令会打印出一个提交，后跟一个长哈希值，然后是提交的作者、日期和注释。如果有很多提交，则使用：

```
git log --oneline README.md
```

这将生成更易读的文件历史记录。较短的哈希值也使选择文件版本更加容易。

```
git checkout 38cd1c9 README.md
```

这将把 README.md 还原到其初始提交版本。在文本文件中打开文件以确认。

```
git status
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$ git status
On branch master
Your branch is up to date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	modified:   README.md
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$
```

这将显示 README.md 的状态为已修改。要再次获取 README.md 文件的最新版本，请使用：

```
git checkout HEAD README.md
```

文件将恢复到最新的检入版本。Git log 和 checkout 是容易记住的简单命令。使用 add、commit 和 push 命令，你将能够跟踪文件并查看修订版本之间的变化。Git 太棒了！

