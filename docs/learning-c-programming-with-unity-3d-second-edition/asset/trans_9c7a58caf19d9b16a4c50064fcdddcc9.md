

本类的头部还包含了 using System.IO，这是随 .NET 一起提供的众多有用 C# 库之一，为 Unity 3D 提供了大量可用工具。这为我们提供了 StreamWriter，这是一个文件实用工具，只要拥有文件路径，就可以将文件写入磁盘。在此示例中，我们使用了 ProjectPath 并添加了文件名。ProjectPath 指向计算机上存储项目的目录，因此您的路径可能与注释中所示的路径不同。

然后我们获取一个长字符串，每个值之间用 '\n' 分隔。这样以后就可以将字符串拆分成可用的部分。然后我们将 defaultPattern 字符串交给 StreamWriter 写入磁盘。写入器需要关闭才能完成对文件的写入。

```csharp
public static string ReadPattern()
{
    string filePath = ProjectPath + "\\pattern.txt";
    // filePath = C:\Users\user name\Documents\BookContents\Chapter7\pattern.txt

    StreamReader reader = new StreamReader(filePath);
    string readPattern = reader.ReadToEnd();
    // reads something like "Treadmill_Left\nTreadmill_Center\nTreadmill_Right\n"
    /* until it reaches the end of the file. */
    reader.Close();
    return readPattern;
}
```

读取该文件时，我们看到非常相似的模式。StreamReader 获取相同的路径。然后使用 ReadToEnd() 将文件内容读取到字符串中。完成后，在返回字符串之前关闭读取器。

```csharp
public static string[] PatternToArray(string pattern)
{
    //remove trailing '\n'
    pattern.TrimEnd(new char[] { '\n' });
    /* if there was a "Treadmill_Center\n" at the end this will
     * cut it off. */

    string[] patternArray = pattern.Split('\n');
    /* breaks this into string[] { "Treadmill_Center", "Treadmill_Left" }
     * an array with each string part between the \n chars. */
    return patternArray;
}
```

要将字符串拆分为数组，我们查找 "\n" 字符以将字符串拆分成更小的部分。这同时完成了几件事。首先，我们有一堆可用的较小字符串，string[] 数组中的每个对象都是字符串中写入的值之一。其次，我们知道写入字符串的段数有多少。

```csharp
string pattern = TreadmillManager.ReadPattern();
// gets the pattern of segments from disk

string[] obstacleArray = TreadmillManager.PatternToArray(pattern);
// gets the converted string to string[]{ "Treadmill_Left", "Treadmill_Center" } etc...

int numSegments = obstacleArray.Length;
// get the number of segments in the array

for (int i = 0; i < numSegments; i++)
{
    switch (obstacleArray[i])
    {
        case "Treadmill_Empty":
            new TreadmillSegment(0.015f, ObstacleType.Treadmill_Empty, ref UpdateTreadmill);
            break;
        case "Treadmill_Center":
            new TreadmillSegment(0.015f, ObstacleType.Treadmill_Center, ref UpdateTreadmill);
            break;
        case "Treadmill_Left":
            new TreadmillSegment(0.015f, ObstacleType.Treadmill_Left, ref UpdateTreadmill);
            break;
        case "Treadmill_Right":
            new TreadmillSegment(0.015f, ObstacleType.Treadmill_Right, ref UpdateTreadmill);
            break;
    }
}
```

要使用此功能，我们从 TreadmillManager.ReadPattern() 读取模式，它返回 pattern.txt 文件的内容。然后我们使用 TreadmillManager.PatternToArray() 将其转换为数组，该方法返回一个 string[] 数组。我们知道要创建多少个段，因此使用 numSegments 值的 for 循环允许我们检查数组中的每个对象是否为字符串。switch 语句使用 case "Treadmill_Empty"、"Treadmill_Center"、"Treadmill_Left" 和 "Treadmill_Right" 为 TreadmillSegment() 构造函数提供正确的 ObstacleType。

```csharp
public static void AppendPattern(ObstacleType obstacle)
{
    string previousPattern = ReadPattern();
    /* previous pattern must be like "Treadmill_Center" since we
     * trim the trailing \n */
    string newPattern = previousPattern + "\n" + obstacle.ToString();
    /* this adds a new "Treadmill_Left + "\nTreadmill_Center" */
    /* to the end of the previous string */

    string filePath = ProjectPath + "\\pattern.txt";
    // filePath = C:\Users\user name\Documents\BookContents\Chapters\Chapter7\pattern.txt
    StreamWriter writer = new StreamWriter(filePath);
    writer.Write(newPattern);
    writer.Close();
}
```

为了使事情更有趣，我们可以向 TreadmillManager 添加更多功能，例如一个向文本文件追加更多障碍物的系统。在这里，我们将 ObstacleType 转换为由 '\n' 字符开头的字符串，以便在新行上创建每个追加的对象。

当我们以以下方式使用 TreadmillManager 时：

```csharp
TreadmillManager.WritePatternExample();
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Center);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Center);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Center);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Empty);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Empty);
TreadmillManager.AppendPattern(ObstacleType.Treadmill_Empty);
```

生成的文本文件如下所示：

- 1 Treadmill_Left
- 2 Treadmill_Center
- 3 Treadmill_Right
- 4 Treadmill_Right
- 5 Treadmill_Center
- 6 Treadmill_Left
- 7 Treadmill_Center
- 8 Treadmill_Center
- 9 Treadmill_Center
- 10 Treadmill_Empty
- 11 Treadmill_Empty
- 12 Treadmill_Empty

允许您读写磁盘的工具需要使用一些额外的技巧，以避免在游戏运行时中断游戏。大文件可能导致游戏卡顿或出现故障，您会丢失一两帧。我们将在第 7.18 节中学习一些技巧，届时我们将介绍一个系统，该系统允许游戏在后台运行新任务的同时继续运行。

## 7.10.3 我们学到了什么

随着我们向工具箱中添加新技巧，我们需要考虑如何使用它们。尽管这些技巧只不过是组织性的，甚至只是为了练习，但使用它们很重要。练习是我们提高编码技艺的唯一方式。每学习一种新工具，我们都应该使用它。

这并不总是会变得更好。在许多情况下，不当使用这些技巧中的某些技巧，当其他程序员遇到您使用某些有趣的新编程技巧时，可能会给他们带来问题。只有积累了一些经验后，您才能更好地以适当的方式部署这些技巧。在此之前，请经常使用它们，直到您发现需要使用不同技巧的情况。

## 7.11 预处理器指令

我们生活在一个计算机多样化的时代，PC 和移动设备共享代码。作为游戏开发者，更重要的日常考虑是，我们必须考虑 Unity 3D 编辑器与编辑器在 Windows、OSX、iOS 和 Android 上生成的游戏之间的差异。为了进一步使开发过程复杂化，每个平台在如何访问本地存储或图形方面可能包含许多差异。

用于启用或禁用代码块的系统称为 _预处理器指令_，它有点像注释，可以使用逻辑来绕过或启用代码块。许多指令已经由 Unity 3D 编辑器定义；这些包括专门在针对特定平台（如移动设备或主机）时启用的指令。

### 7.11.1 基本示例

要跟随学习，请使用第 7 章 Unity 项目，打开 PreprocessorDirectives_Scene 并找到附加到同名游戏对象上的 PreprocessorDirectives 脚本。预处理器放置在文件通常头部的上方。PreprocessorDirectives 是通过使用井号 define（#define）后跟一个标识符来创建的。

```csharp
#define TESTING
```

指令的定义位于新 C# 文件中包含的 using UnityEngine 和其他 using 语句之前。这还提供了使用预处理器指令来定义是否在文件中包含 using 语句。

```csharp
#if TESTING
using DOTNET = System.Diagnostics;
#endif
using UnityEngine;
```

这意味着我们可以仅为了测试而包含 dot net 库中的诊断库。为了将特定代码块限制在特定任务或范围内，TESTING 的定义由 #if 和 #endif 用于创建 TESTING 允许的启用代码范围。为了使使用更加简单，System.Diagnostics 被重命名为 DOTNET 以

```csharp
void Start()
{
    Debug.Log("UNITY DEBUG TEST");
#if TESTING
    DOTNET.Debug.WriteLine("DOT NET TEST");
#endif
}
```

继续往下看，我们在 Start() 函数中看到了 #if TESTING，后跟 DOTNET.Debug.WriteLine("DOT NET TEST");，然后是 #endif 以结束指令作用域的语句。这段代码的结果使我们可以轻松选择要打开或关闭的代码块。在 Visual Studio 中，单击 Attach to Unity 按钮，或进入 Debug 菜单并选择 Start Debugging。然后返回 Unity 以启动游戏。

![](img/c2d973d966e3bd0374c67db0671bafd0_517_0.png)

