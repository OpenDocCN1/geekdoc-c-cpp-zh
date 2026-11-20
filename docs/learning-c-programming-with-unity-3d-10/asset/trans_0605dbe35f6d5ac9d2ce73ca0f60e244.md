

# 8.4.1 Diff 和 Merge

当你编写新代码或进行修改时，你会想要将更改推送或签入到主机。然而，在你进行修改的同时，另一位程序员可能也已经向你一直在处理的同一文件签入了一些更改。如果我们以争论变量命名为起点来处理代码，可以从 OriginalNumber 开始。

要开始合并，你需要从主干获取或拉取最新修订版。通常，合并可以自动完成。它将主干中的代码集成到你的代码中。合并让你有机会检查在集成最新修订版后，你的工作是否仍能正常运行。

如果更改重叠，自动合并可能会失败。这些冲突需要手动合并。合并有时会让人头疼，尤其是当其他人也修改了你正在处理的语句时。要检查你的代码与他/她代码之间的差异，Git 有一个名为 diff 的工具，diff 是 differences 的缩写。要了解检查更改代码时发生了什么，让我们看看以下示例。

```
using UnityEngine;
using System.Collections;
public class NewBehaviourScript : MonoBehaviour
{
    public int OriginalNumber;
}
```

在 April 的机器上，她将以下代码添加到 NewBehaviourScript.cs 并推送更改。现在 OriginalNumber 被 AprilsNumber 替换。

```
using UnityEngine;
using System.Collections;
public class NewBehaviourScript : MonoBehaviour
{
    public int AprilsNumber;
}
```

与此同时，你想在代码中使用自己的数字，但还没有机会签入。

```
using UnityEngine;
using System.Collections;
public class NewBehaviourScript : MonoBehaviour
{
    public int AlexsNumber;
}
```

这意味着同一文件存在多个版本：你完成工作的文件、其他人完成工作的文件，以及你们俩最初使用的服务器上的文件。每个与服务器上的文件存在差异的文件都可以被视为一个分支。这就是为什么服务器被认为拥有主干。每个偏离主干的内容在合并回主干之前都可以被视为一个分支。

添加一条注释，表示我们想将名称更改为 Alex，然后按下 Commit 按钮。一旦我们按下 Sync 将提交推送到服务器，就会出现问题。

将代码合并回主干需要将你的代码和同事程序员的代码加在一起。在某些情况下，在你的添加被签入之前，可能需要进行多次合并。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_612_0.png)

当你尝试同步到最新修订版时，会出现冲突。不幸的是，我们被告知需要打开一个 shell，但唉！GitHub 的图形用户界面（GUI）还不够成熟，所以我们不得不暂时使用键盘。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_612_1.png)

输入以下命令：

```
git mergetool -t kdiff3
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_613_0.png)

左侧是原始文件；你可能能看出这一点，因为它使用的是 public int OriginalNumber。中间是 Alex 机器上的本地文件，其中的更改是将 OriginalNumber 改为 AlexsNumber。右侧是远程机器，April 在那里将值更改为 AprilsNumber。底部面板反映了我们想要使用的版本。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_613_1.png)

按下 B 可使用本地更改解决冲突。同样，C 使用远程文件。或者我们可以同时使用 B 和 C 将两个 int 添加到文件中。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_614_0.png)

当我们选择好要使用的版本后，按下 Save 然后关闭 KDiff3。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_614_1.png)

GitHub 会捕获更改并记录你已解决冲突。会有一些 KDiff3 留下的剩余 .orig 文件，但我们可以从提交中取消勾选它们。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_615_0.png)

对于优秀程序员来说，代码合并已成为日常工作，学习如何合并文件需要一些练习。为了加快进度，还需要随 GitHub 安装另一款软件。GitHub 软件自带一个名为 GitDiff 的 diff 工具。因为 Git 源自命令行，所以 diff 工具没有 GUI。这很不幸，因为大多数初学者程序员觉得命令行界面很难使用，而且有很多带有 GUI 的替代方案。

# 8.4.2 KDiff3

一种名为 KDiff3 的常用开源合并软件可于 http://kdiff3.sourceforge.net/ 获得，该软件适用于 OS X、Windows 和 Linux。WinMerge 是另一种流行的差异比较和合并工具，但仅适用于 Windows。还有其他看起来更好的替代方案，但你需要支付 50 到 200 美元才能获得它们，因此本章将跳过这项投资。幸运的是，它们都做同一件事：比较两个不同的文件，并允许你选择要保留的更改。

不幸的是，KDiff3 不是 GitHub 使用的默认合并工具；与其使用在 shell 中运行的内置工具，不如使用看起来真正像现代软件的工具。为此，我们需要编辑一个 .gitconfig 文件。

在 Windows 上，.gitconfig 文件位于用户目录中；安装 GitHub 后会出现此文件。对我而言，这个目录是 C:\Users\alexokita；在该目录中，有一个 .gitconfig 文件，其中已经输入了一些设置：[user] name = username 和一个电子邮件地址。我们将向此文件添加一些新参数，以告知 GitHub 我们正在使用外部工具进行差异比较和合并。

合并涉及你一直在处理的版本，即本地文件。远程文件是来自 GitHub 的传入文件。然后还有基础文件，远程和本地将其作为共同的原始文件。

KDiff3 是一个简单的合并工具。当你比较两个不同的文件时，左侧显示你的版本，右侧显示服务器上的文件。颜色编码会突出显示已更改且可以自动合并的行，以及需要关注的行，因为自动合并不可能。

对于每个冲突，你需要选择要使用的版本，A 或 B。通常，如果你对某个特定文件工作了很长时间，你可能已经修改了许多行代码。这通常会增加你需要合并的冲突数量。

# 8.4.3 避免冲突

使用注释可以轻松避免冲突。注释掉损坏的代码段可以让自动合并更容易跟踪差异并自动合并文件。在注释掉的部分后跟上新的代码段，以保持一切按预期工作。

## 8.4.4 我们学到了什么

一旦所有合并都已完成，并且你已经测试了代码以确保一切仍按预期工作，就是时候将更改推送回服务器了。此时，最好提醒你的同事程序员在做更多更改之前获取最新版本。

沟通仍然是解决代码冲突的最佳方式。确保代码集成良好需要与每个人交谈，以确保你的更改不会覆盖其他人正在处理的内容。每个人都有自己的编码风格。C# 足够灵活，允许不同的理念协同工作。

对风格的容忍既有好处也有坏处。当程序员需要阅读彼此的代码时，理念可能会演变成关于对象应如何交互或代码应如何编写的争论。只有通过适当的沟通，才能达成和平解决方案。

## 8.5 调试

调用栈并非编程语言书籍中始终提到的内容。然而，调用栈是调试代码的组成部分。在实践中，调用栈是任何编程环境的重要组成部分。MonoDevelop 的默认设置允许你编写代码。当你通过调试器将 MonoDevelop 连接到 Unity 3D 时，会弹出几个新窗口。我们将介绍不同的窗口及其用法。

访问器使调试容易得多。让我们看看以下场景：我们有一个 GUI 对象，用于列出场景中的 GameObjects。在没有变量访问器的设置中，我们有以下类，它完成了此示例所需的设置。

在 Debugging 项目中，我们有一个简单的场景，其中脚本 Game.cs 附加到 Main Camera，并且在场景中有一个带有附加的 Problem.cs 类的盒子，目前该类什么也不做。我们将看看 Main Camera 当前的工作方式。

### 8.5.1 调试访问器

所谓副作用，是指影响被调用函数作用域之外变量的更改。没有属性访问器，这些副作用可能很难追踪，正如我们将看到的。

```
using UnityEngine;
using System.Collections;

public class Game : MonoBehaviour
{
    public GameObject[] GameObjects;
    public static string MyText = "";
    //Use this for initialization
    void Start ()
    {
        GameObjects =
            GameObject.FindObjectsOfType(typeof(GameObject)) as GameObject[];
        for (int i = 0; i < GameObjects.Length; i++)
        {
            MyText += GameObjects[i].name + "\n";
        }
    }

    void OnGUI()
    {
        GUI.BeginGroup(new Rect(0, 0, 300, 100));
        GUI.Box(new Rect(0, 0, 300, 100), MyText);
        GUI.EndGroup();
    }
}

