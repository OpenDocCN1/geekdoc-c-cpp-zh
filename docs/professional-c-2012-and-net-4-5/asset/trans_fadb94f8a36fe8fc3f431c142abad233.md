

```csharp
internal class WhatsNewChecker
{
    private static readonly StringBuilder outputText = new StringBuilder(1000);
    private static DateTime backDateTo = new DateTime(2010, 2, 1);

    static void Main()
    {
        Assembly theAssembly = Assembly.Load("VectorClass");
        Attribute supportsAttribute =
            Attribute.GetCustomAttribute(
                theAssembly, typeof(SupportsWhatsNewAttribute));
        string name = theAssembly.FullName;
        AddToMessage("*Assembly: " + name);

        if (supportsAttribute == null)
        {
            AddToMessage(
                "This assembly does not support WhatsNew attributes");
            return;
        }
        else
        {
            AddToMessage("Defined Types:");
        }

        Type[] types = theAssembly.GetTypes();
        foreach (Type definedType in types)
            DisplayTypeInfo(definedType);

        MessageBox.Show(outputText.ToString(),
            "What's New since " + backDateTo.ToLongDateString());
        Console.ReadLine();
    }
}
```

Main 方法首先加载 VectorClass 程序集，然后验证它是否标记了 SupportsWhatsNew 特性。你知道 VectorClass 已应用了 SupportsWhatsNew 特性，因为你刚刚编译过它，但如果用户可以选择要检查哪个程序集，进行此检查是有价值的。

假设一切正常，你使用 Assembly.GetTypes 方法获取此程序集中定义的所有类型的数组，然后遍历它们。对于每个类型，你调用一个名为 DisplayTypeInfo 的方法，该方法将相关文本（包括任何 LastModifiedAttribute 实例的详细信息）添加到 outputText 字段。最后，你显示包含完整文本的消息框。DisplayTypeInfo 方法如下所示：

```csharp
private static void DisplayTypeInfo(Type type)
{
    // make sure we only pick out classes
    if (!type.IsClass)
    {
        return;
    }

    AddToMessage("\nclass " + type.Name);
    Attribute[] attribs = Attribute.GetCustomAttributes(type);
    if (attribs.Length == 0)
    {
        AddToMessage("No changes to this class\n");
    }
    else
    {
        foreach (Attribute attrib in attribs)
        {
            WriteAttributeInfo(attrib);
        }
    }

    MethodInfo[] methods = type.GetMethods();
    AddToMessage("Changes to METHODS of this class:\n");
    foreach (MethodInfo nextMethod in methods)
    {
        object[] attrib2 =
            nextMethod.GetCustomAttributes(
                typeof(LastModifiedAttribute), false);
        if (attrib2 != null)
        {
            AddToMessage(
                nextMethod.ReturnType + " " + nextMethod.Name + "()");
            foreach (Attribute nextAttrib in attrib2)
            {
                WriteAttributeInfo(nextAttrib);
            }
        }
    }
}
```

请注意，此方法中首先要做的是检查传入的 Type 引用是否实际表示一个类。因为为了保持简单，你已指定 LastModified 特性只能应用于类和成员方法，因此如果该项不是类（可能是类、委托或枚举），进行任何处理都是浪费时间。

接下来，你使用 Attribute.GetCustomAttributes 方法确定此类是否附加了任何 LastModifiedAttribute 实例。如果是，你使用名为 WriteAttributeInfo 的帮助器方法将它们的详细信息添加到输出文本中。

最后，你使用 Type.GetMethods 方法遍历此数据类型的所有成员方法，然后对每个方法执行与对类相同的操作——检查它是否附加了任何 LastModifiedAttribute 实例；如果是，你使用 WriteAttributeInfo 显示它们。

下面的代码展示了 WriteAttributeInfo 方法，该方法负责确定针对给定 LastModifiedAttribute 实例应显示什么文本。请注意，此方法接收一个 Attribute 引用，因此需要先将其强制转换为 LastModifiedAttribute 引用。完成此操作后，它使用最初为该特性定义的属性来检索其参数。它会确认特性的日期足够近期，然后再将其添加到要显示的文本中：

```csharp
private static void WriteAttributeInfo(Attribute attrib)
{
    LastModifiedAttribute lastModifiedAttrib =
        attrib as LastModifiedAttribute;

    if (lastModifiedAttrib == null)
        return;

    // check that date is in range
    DateTime modifiedDate = lastModifiedAttrib.DateModified;
    if (modifiedDate < backDateTo)
    {
        return;
    }
    AddToMessage(" MODIFIED: " +
        modifiedDate.ToLongDateString() + " :");
    AddToMessage(" * " + lastModifiedAttrib.Changes);
    if (lastModifiedAttrib.Issues != null)
    {
        AddToMessage(" Outstanding issues: " +
        lastModifiedAttrib.Issues);
    }
}
```

最后，这是帮助器 AddToMessage 方法：

```csharp
static void AddToMessage(string message)
{
    outputText.Append("\n" + message);
}
```

运行此代码会产生图 15-2 所示的结果。

请注意，在列出 VectorClass 程序集中定义的类型时，你实际上会获取两个类：Vector 和嵌入的 Vector.Enumerator 类。此外，请注意，由于 2 月 1 日的 backDateTo 日期被硬编码到代码中，你只会获取日期为 2 月 14 日（添加集合支持时）的特性，而不会获取日期为 2 月 10 日（添加 IFormattable 接口时）的特性。

## 摘要

没有一章能够涵盖反射的整个主题，这是一个值得单独成书的广泛主题。相反，本章说明了 Type 和 Assembly 类，它们是你可以通过其访问反射提供的广泛功能的主要入口点。

此外，本章演示了反射的一个特定方面，你可能比任何其他方面都更频繁地使用它——即检查自定义特性。你学习了如何定义和应用自己的自定义特性，以及如何在运行时检索有关自定义特性的信息。

![](img/9fdff676649c44eb6299d9627f96c2c3_452_0.png)

## 图 15-2

## 错误和异常

## 本章内容？

- 查看异常类
- 使用 try...catch...finally 捕获异常
- 创建用户定义的异常
- 检索调用方信息

## 本章的 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitlecgi?isbn=1118131425 的“下载代码”选项卡中。本章的代码分为以下主要示例：

- 简单异常
- 请求冷呼叫
- 调用方信息

## 简介

错误会发生，并且并非总是由编写应用程序的人造成。有时，你的应用程序会因为最终用户发起的操作而生成错误，或者可能仅仅是由于你的代码运行的环境上下文。无论如何，你都应该预料到应用程序中会发生错误，并相应地编写代码。

.NET Framework 增强了处理错误的方式。C# 处理错误条件的机制使你能够为每种类型的错误条件提供自定义处理，并将识别错误的代码与处理错误的代码分开。

无论你的代码写得多么好，你的程序都应能够处理可能发生的任何错误。例如，在代码进行某些复杂处理的过程中，你可能会发现它没有权限读取文件，或者在发送网络请求时，网络可能会中断。在这种情况下，方法仅返回适当的错误代码是不够的——可能有 15 或 20 个嵌套方法调用，因此你真正希望程序做的是跳回所有这些调用，完全退出任务并采取

