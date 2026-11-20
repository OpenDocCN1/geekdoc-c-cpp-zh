

## 3.14 注释

在 Start() 和 Update() 函数之前，你会注意到 MonoDevelop 中有一些绿色文本。这两行分别标注为 // Use this for initialization 和 // Update is called once per frame，它们是注释。// 运算符表示 // 及其后的所有内容对编译器不再可见。

注释就像代码中的面包屑，帮助你在代码中保留笔记。一旦开始新行，// 就不再适用，下一行现在可见。

```
// these are not the lines you are looking for . . .
```

程序员出于多种原因使用注释。大多数情况下，注释用于描述函数的用途。注释经常作为代码编写者和其他人的笔记留下。有时，当函数令人困惑或无法始终正常工作时，可以将注释作为“待办事项”列表留下。

一旦我们开始编写自己的函数，就会想留下注释，帮助自己记住编写时的想法。偶尔，如果需要帮助，可以向朋友表明我们的意图。你可以留下类似 //I'm still working on this, I'll get back to it tomorrow .. 的注释，如果你还在处理某段代码。

或者你可以请求帮助，//help, I can't figure out how to rotate the player, can someone else do this?! 是一个简单的短注释。即使是专业程序员也会为同事留下注释，让所有可能查看其工作的人了解代码中发生了什么。

在不止一个案例中，大型代码库中的注释在公开发布前需要清理。负责的工程师需要从注释中删除粗言秽语，以避免公开嘲笑。在某些情况下，代码中的注释还诋毁了竞争的游戏引擎。

当注释需要多行时，请使用以下表示法：

```
/* this is a multiline comment
which can carry on to other lines
you can keep on writing anything
until you get to the following */
```

/* 和 */ 之间的任何内容都会被 C# 编译器忽略。程序员在文件顶部留下注释来介绍类，这通常是一个好习惯。例如，在为他人编写的类中，常见以下内容：

```
/* Player class written by Alex Okita
This class manages the player's data and logic
*/
```

注释的使用不仅限于简单语句。它们通常会用额外元素装饰，以便突出显示。

```
/* ************************************************************
* This comment was written by Alex Okita *
************************************************************ */
```

注释还有其他几种用途会很有用；例如，在测试代码时，你可以注释掉已知有效的代码段，并在旁边测试新代码。如果测试不奏效，你可以随时清除它并取消注释掉有效的代码。我们将在本章后面探讨这个想法。

在同一行代码上使用注释也是常见做法。

```
void MyFunction () {
    int someInt = 0;//declaring some regular integer as 0
}
```

我们可以告知阅读代码的任何人特定语句在做什么。虽然我们希望注释写得聪明，但如果在代码中添加太多注释，真正重要的语句就会在一堆无关紧要的话语中丢失。

注释对于测试不同的代码集合也很有用。当你学习不同行为如何影响函数结果时，保留不同版本的代码通常很有用。在尝试调试问题并消除代码行而无需完全删除它们时，情况常常如此。

```
void MyFunction () {
    int someInt = 0; //I print 0 through 10
    //int someInt = 3;//starts at 3
    //int someInt = 11;//this won’t print
    while(someInt < 10) {
        print(someInt);
        someInt++;
    }
}
```

可以使用注释来测试各种测试用例，以便在不同语句之间进行选择。在上面的代码片段中，someInt 有三种不同的声明方式。取决于哪一行未被注释，我们可以在不同值之间进行选择。

我们可以在语句后面的下一行留下另一个注释，提醒我们结果是什么。对于覆盖整个代码段，使用 /* */ 形式的注释更容易。

```
void MyFunction () {
    int someInt = 0; //I print 0 through 10
    //int someInt = 3;//starts at 3
    //int someInt = 11;//this won’t work, so leave me out.
    //Trying out new code here
    for(i = 0; i < someInt; i++) {
        print(someInt);
    }
    //the code below will do the same thing.
    /*
    while(someInt < 10) {
        print(someInt);
        someInt++;
    }
    */
}
```

在上面的代码中，我们注释掉了 for 循环后面的 while 循环，它完成相同的任务。这样，我们可以通过切换哪个循环被注释，轻松在两个不同的循环之间切换。程序员经常在函数中留下被注释掉的代码段，以便验证他们添加的新代码的有效性。

注释的 /* */ 表示法也可以用于较小的位置。每当出现 // 表示法时，同一行上的所有内容都会被注释掉。使用 /* */ 表示法，我们可以隐藏一行代码中的一段。

```
while(someInt </*100*/100) {
    print(someInt);
    someInt++;
}
```

例如，我们可以隐藏 while 循环中的 10，并将其完全替换为另一个数字。/*10*/ 对计算机隐藏，因此 100 是计算机看到的条件的唯一部分。这很容易变得有点丑陋，因为单个语句可能会被拉长并变得难以阅读。

```
Vector3/* this is the x variable */1.0f, 2.0f*/ - that was the Y variable*/,/* the z */3.0f/*variable is here*/);
```

尽管上述代码完全有效，但不建议在代码中出现这种情况。当混入太多注释时，简单的声明会变得相当丑陋。

### 3.14.1 行号

MonoDevelop 中的每行代码都在编辑器左侧的边距中标出。当 Unity 3D 遇到拼写错误或某些意外字符时，会在控制台面板中指示。

```
// Use this for initialization
void Start ()
{
    ?
}
```

在此示例中，我只是在 Start() 函数中间添加了 ?。Unity 3D 通过向控制台面板输出以下内容来告诉我们此添加。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_104_0.png)

错误告诉我们：Example.cs(9,17): error CS1525: Unexpected symbol `?'。 (9,17) 告诉我们错误发生的位置。第一个数字是行号。在提到的源代码中，我们在第 9 行添加了 ?。17 告诉我们字符位于第 17 列，即从左数第 17 个字符位置。如果你从左边数空格数量，会数到 17 并找到 ?，Unity 3D 正在对此报错。

这是一个更精确的错误示例，但我们并不总是如此幸运。通常，指示的行多多少少是开始查找错误的起点。很难说代码中何时以及如何发生各种错误，但一般来说，语法错误通常相当容易修复。当代码本身使用正确的语法但结果错误或偏离预期行为时，就会出现困难。

发生这种情况时，我们将不得不使用其他技术来追踪错误。我们将把这些技术留到准备好时再使用。目前，我们只需专注于学习正确的语法和注释。

### 3.14.2 代码折叠

```
using UnityEngine;
using System.Collections;

public class Example : MonoBehaviour
{
    /*
     * Code folding can be handy!
     * you don't need to have this
     * open all the time,
     * just expand this to see
     * the rest of the comment!
     */
    // Use this for initialization
    void Start ()
    {

    }
}
```

当你在长注释中使用 /* */ 表示法添加 a 时，MonoDevelop 会识别你的注释。

```
public class Example : MonoBehaviour
{
    { /* Code folding can be handy! ... */ }
    // Use this for initialization
    void Start ()
    {

    }

}
```

单击行号列中的小方框将把注释折叠为一行。此功能在大多数现代 IDE（集成开发环境）中都有，这些 IDE 用于编写 C#。在重写大段代码时，此功能也很有用，因为它减少了任何分心。

```
public class Example : MonoBehaviour
{
    { /* Code folding can be handy! ... */ }
    // Use this for initialization
    void Start ()
    {
        //focus on what you're doing!
    }

}
// Update is called once per frame
void Update () {...}
```

