

```csharp
try
{
    i = CheckInput(input);
}
catch (MyException e)
{
    i = e.Number;
    if(i)
    Debug.Log("i = " + i);
}
```

有了上面的代码，我们能够减少 catch{} 语句的数量，同时仍然获得相同的功能。向 catch 语句添加更多逻辑将使我们能够更好地处理不同的情况。

```csharp
catch (MyException e)
{
    i = e.Number;
    if(e.Message == "too high")
    {
        Debug.Log("use a lower number");
    }
    else if (e.Message == "null")
    Debug.Log("input a number");
}
```

一旦捕获异常，我们就可以检查是什么情况抛出了消息，然后做出相应的反应。在无法穷举所有可想象情况的情况下，我们还有一个最后的关键字可以帮助我们。

## 7.12.4.4 Finally

要完成我们的 try{}-catch{} 语句，可以添加一个 finally{} 语句。由于这里没有做任何复杂的操作，我们只需要以下内容：

```csharp
finally
{
    Debug.Log("done!");
}
```

在这种情况下，finally{} 语句是不必要的。finally 在需要事先进行某些清理操作的函数中非常有用。

## 7.12.5 Try-Catch and Finally in Use

为了继续本教程，我们需要添加另一个指令。这次我们添加 System.IO。

```csharp
using UnityEngine;
using System.Collections;
using System;
using System.IO;
```

这段代码将使我们能够读取或写入磁盘上的文件。在本示例中，我们迄今为止忽略了 Start() 函数，因此我们将使用它来写入单个文件。

```csharp
void Start()
{
    FileStream file = null;
    FileInfo fileInfo = null;
    try
    {
        fileInfo = new FileInfo("C:\\file.txt");
        file = fileInfo.OpenWrite();
        for (int i = 0; i < 255; i++)
        {
            file.WriteByte((byte)i);
        }
    }
    catch (UnauthorizedAccessException e)
    {
        Debug.LogWarning(e.Message);
    }
    finally
    {
        if (file != null)
        {
            file.Close();
        }
    }
}
```

将此添加到 start 函数后，我们使用 try{} 创建一个名为 file.txt 的新文件。创建后，我们打开它以进行写入，然后使用 file.WriteByte() 添加一堆字符。如果我们不允许写入此目录，我们会使用 UnauthorizedAccessException e 捕获该问题，并让 Unity 3D 告诉我们是否出现了问题。如果文件已写入，则通过 finally{} 块将其关闭。

## 7.12.6. What We've Learned

此处使用的表示法创建了一种干净整洁的方式来创建文件、检查问题并完成文件写入过程。块清晰明了，遵循了正确的程序。我们还对字体中的所有不同字符有了有趣的了解。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_536_0.png)

在 file.txt 中，在开始看到字母和数字之前，我们会得到许多奇怪的字符。除了不寻常的字符外，了解 try-catch-finally 过程对于使用网络连接非常重要。

当通过超文本传输协议（HTTP）从互联网获取图像或从 Web 服务器获取模型来设置连接时，我们需要确保连接没有在中途断开。可能用户名或密码不正确。所有这些情况都需要在到达 finally{} 块并假设一切按预期进行之前被捕获。

在 file.txt 写入后，您可以获取文件属性并将其更改为只读。这将抛出异常，您将得到以下错误：

```
Access to the path "C:\file.txt" is denied.
UnityEngine.Debug:LogWarning(Object)
Warnings:Start () (at Assets/Warnings.cs:26)
```

这意味着 try{} 块失败了，catch{} 块被激活。当到达 finally{} 块时，文件为 null 且不需要关闭。

Unity 3D 会经常抛出许多不同类型的异常。您很可能需要移动一个对象，并希望捕获数字失控的情况，或者怀疑可能会抛出除以零异常。如果您使用 try{} 和 catch{}，这些情况更容易处理。

## 7.13 IEnumerator

枚举是一种系统，您可能从某处获取数据，但数据仅通过特定方法呈现给您。在这种情况下，IEnumerator 到底是什么？带前缀的字母是 I，所以有某种接口，但这到底意味着什么？IEnumerator 是我们用于任何类型对象数组的东西。

问题是从一个长项目列表开始。通常的 for(int i = 0; i < array.Length; i++) 在大多数情况下工作正常，事实上您只需使用它即可。有些情况下，某些数据不是以数组形式呈现，而是以 IEnumerator 形式呈现。扩展标记语言（看起来很像数据的网页）并不总是以数组形式向您呈现其数据。我们将在后面关于读取和写入数据的章节中了解更多相关信息。

在这种情况下，我们被迫使用 foreach 或 while 循环。但是，这些循环的使用方式并不像您可能预期的那样简单。一旦您了解其工作原理，就会发现遍历大型数组非常容易。

## 7.13.1 Enumeration

在创建自己的枚举器之前，先看看它的用法会更容易。IEnumerator 是一个具有一个属性和两个方法的接口。唯一的属性称为 Current，我们可以使用的两个方法称为 Reset 和 MoveNext。

### 7.13.1.1 A Basic Example

让我们在 Enums 项目的 Assets 目录中找到 Enums 类。

```csharp
using UnityEngine;
using System.Collections;
public class Enums : MonoBehaviour
{
    int[] ints = {3, 7, 11, 13, 17, 23};
    //Used this for initialization
    void Start ()
    {
        IEnumerator o = ints.GetEnumerator();
        while (o.MoveNext())
        {
            Debug.Log(o.Current);
        }
    }
}
```

这是 IEnumerator 作用的一个相当简短的示例。首先我们获取一个整数数组，尽管数组可以是任何类型。我们将数组命名为 ints，只是为了保持简单。数组有一个名为 GetEnumerator() 的方法，它返回 IEnumerator 类型。要使用它，我们可以分配一个变量，在此示例中，将 o 作为 IEnumerator 类型分配给 ints.GetEnumerator()。

o 变量（即 IEnumerator）有几个简单的函数。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_538_0.png)

需要注意的是，IEnumerator o 是一个对象。要将其用于其他用途，我们需要将其强制转换为我们期望的类型。我们稍后需要记住这一点。我们可以在 while 循环之外使用 IEnumerator o。

```csharp
int[] ints = { 3, 7, 11, 13, 17, 23 };
//Use this for initialization
void Start ()
{
    IEnumerator o = ints.GetEnumerator();
    o.MoveNext();
    Debug.Log(o.Current);
    o.MoveNext();
    Debug.Log(o.Current);
    o.MoveNext();
    Debug.Log(o.Current);
    o.MoveNext();
    Debug.Log(o.Current);
    o.MoveNext();
    Debug.Log(o.Current);
    o.MoveNext();
    Debug.Log(o.Current);
    o.MoveNext();
    Debug.Log(o.Current);
}
```

这可能不是使用 IEnumerator 的最高效方式，但这很好地近似了 while 循环内部实际发生的情况。o.MoveNext() 函数调用告诉 o 更改 o.Current 的值。为了更清楚地说明，我们将添加 while 循环为什么有效的原因。

```csharp
int[] ints = { 3, 7, 11 };
//Use this for initialization
void Start ()
{
    IEnumerator o = ints.GetEnumerator();
    if (o.MoveNext())
    {
        Debug.Log(o.Current);
    }
    if (o.MoveNext())
    {
        Debug.Log(o.Current);
    }
    if (o.MoveNext())
    {
        Debug.Log(o.Current);
    }
    if (o.MoveNext())
    {
        Debug.Log(o.Current);
    }
}
```

将 ints 数组缩短为仅三个项目后，我们将看到如果使用 if (o.MoveNext) 来限制 o.Current 是否有值会发生什么。数组长度为三个项目，因此第四个 if 语句返回 false，并且不会打印第四个 o.Current。数组的 IEnumerator 函数为我们提供了一个有用的小技巧，用于涉及数组的任务。

### 7.13.1.2 What Doesn't Work

对于涉及数组的许多基本任务，您可能会使用 foreach 语句。如果不使用 foreach 语句，以下代码片段可以独立工作。

```csharp
void Start ()
{
    string[] strings = {"A", "B", "C"};
    IEnumerator IEString = strings.GetEnumerator();
    foreach (string s in IEString)
        Debug.Log(s);
}
```

使用 foreach 语句时，我们可能会期望 IEString 包含一些有用的内容，就像它是一个简单的数组一样。然而，事实并非如此。IEnumerator 类型并没有直接提供对其内容的访问权限。同样有趣的是，如果您请求 IEString.Current，找到的第一个值是空的。

```csharp
void Start ()
{
    string[] strings = {"A", "B", "C"};
    IEnumerator IEString = strings.GetEnumerator();
    Debug.Log(IEString.Current);
}
```

尝试运行上面的代码示例，您将收到运行时错误消息。

```
InvalidOperationException: Enumerator has not started.
System.Array+SimpleEnumerator.get_Current ()
(at /Applications/buildAgent/work/b59a7d7fdf9f5584/mcs/class/corlib/System/
Array.cs:1874)
EnumStr.Start () (at Assets/Enums.cs:10)
```

枚举过程似乎尚未启动。这要求在 IEnumerator 变量的 Current 对象具有某种值之前，至少使用一次 MoveNext()。正如我们所见，有多种方法可以使用 MoveNext() 从 IEnumerable 数据类型的 Current 属性获取值。

花点时间思考一下正在发生什么。IEnumerator 是由 C# 程序员编写的接口类。它的创建是为了为您（程序员）提供一种方法，以构建一个可以平稳融入您代码中的一致接口。一旦实现，其他程序员可以像使用任何其他 IEnumerator 一样使用您的类。您可以将其视为为您的类添加一个方便的功能。但是，为了充分实现该功能并确保它按您的意愿工作，您需要了解其预期的工作方式。

